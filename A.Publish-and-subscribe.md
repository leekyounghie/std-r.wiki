https://www.meteor.com/tutorials/react/publish-and-subscribe
***
### 전체 진행 단계
1. 전체 자료를 클라이언트에 전송할 필요가 없슴
2. autopublish 패키지 삭제 => 수동으로 구현
3. 사용자의 데이터 내려받도록 서버에서 필터링 구현

```shell
> meteor remove autopublish or remove insecure line 21 in .meteor/packages
```
***
imports/api/tasks.js
```javascript
import { Meteor } from 'meteor/meteor';
import { Mongo } from 'meteor/mongo';
import { check } from 'meteor/check';

export const Tasks = new Mongo.Collection('tasks');

// autopublish 패키지 삭제이후 추가
if (Meteor.isServer) {
  // This code only runs on the server
  Meteor.publish('tasks', function tasksPublication() {
    return Tasks.find();
  });
}
//  여기까지

Meteor.methods({
  'tasks.insert'(text) {
    check(text, String);
```
***
imports/ui/App.jsx
```javascript
export default createContainer(() => {

  // autopublish 패키지 삭제이후 추가
   Meteor.subscribe('tasks');
   //  여기까지

  return {
      tasks: Tasks.find({}, { sort: { createdAt: -1 } }).fetch(),
      incompleteCount: Tasks.find({ checked: { $ne: true } }).count(),
      currentUser: Meteor.user(),   // App compo 에서 사용하도록 등록
  };
```
***
여기까지 autopublish 패키지 삭제후 동일 작동완료, 이제부터 중요!!!
***
imports/ui/App.jsx
```javascript
renderTasks() {

  let filteredTasks = this.props.tasks;
  // 체크박스 체크시 => 필터 적용
  if (this.state.hideCompleted) {
    filteredTasks = filteredTasks.filter(task => !task.checked);
  }
  // 삭제
  // return filteredTasks.map((task) => (
  //   <Task key={task._id} task={task} />
  // ));

  // 추가
  return filteredTasks.map((task) => {
  const currentUserId = this.props.currentUser && this.props.currentUser._id;
  const showPrivateButton = task.owner === currentUserId;

  return (
    <Task
      key={task._id}
      task={task}
      showPrivateButton={showPrivateButton}
    />
    );
  });
  // 여기까지

}
```
***
meteor npm install --save classnames
***
imports/ui/Task.jsx
```javascript
import React, { Component, PropTypes } from 'react';
import { Meteor } from 'meteor/meteor';
import classnames from 'classnames';   // meteor npm install --save classnames


// Task compo - single todo item을 여기에 정의
export default class Task extends Component {
  toggleChecked() {

    Meteor.call('tasks.setChecked', this.props.task._id, !this.props.task.checked);
   }

  deleteThisTask() {
    Meteor.call('tasks.remove', this.props.task._id);
  }

  //  아래 3출 추가 버튼 토글
  togglePrivate() {
    Meteor.call('tasks.setPrivate', this.props.task._id, ! this.props.task.private);
  }


  render() {
    // CSS class 는 React에서 className 으로 사용한다.
    // 그래서 CSS style 을 쉽게 변경할 수 있다. 목적) className='checked'
    // 여기 삭제 const taskClassName = this.props.task.checked ? 'checked' : '';

    // 여기 추가
    const taskClassName = classnames({
      checked: this.props.task.checked,
      private: this.props.task.private,
      });

    return (
      <li className={taskClassName}>
        <button className="delete" onClick={this.deleteThisTask.bind(this)}>
          &times;
        </button>

        <input type="checkbox" readOnly
          checked={this.props.task.checked}
          onClick={this.toggleChecked.bind(this)}
        />

        {/* 아래 코드 추가 = 버튼 기능  */}
        { this.props.showPrivateButton ? (
          <button className="toggle-private" onClick={this.togglePrivate.bind(this)}>
            { this.props.task.private ? 'Private' : 'Public' }
          </button>
        ) : ''}
        {/* 여기까지  */}

        {/* text 앞에 username을 보여준다 */}
        <span className="text">
          <strong>{this.props.task.username}</strong>: {this.props.task.text}
        </span>


      </li>
    );
  }
}

Task.propTypes = {
  // Task compo 는 App 에서 상속 받은 task 를 사용한다.
  // propTypes 는 Data type(자료형)을 정의하는 용도로 사용한다.
  task: PropTypes.object.isRequired,
  showPrivateButton: React.PropTypes.bool.isRequired,  // 버튼 기능
};
```

imports/api/tasks.js
```javascript
import { Meteor } from 'meteor/meteor';
import { Mongo } from 'meteor/mongo';
import { check } from 'meteor/check';

export const Tasks = new Mongo.Collection('tasks');

if (Meteor.isServer) {
  // This code only runs on the server
  // Only publish tasks that are public or belong to the current user !!!
  Meteor.publish('tasks', function tasksPublication() {
    return Tasks.find({
      $or: [
        { private: { $ne: true } },
        { owner: this.userId },
      ],
    });
  });
}

Meteor.methods({
  'tasks.insert'(text) {
    check(text, String);

    // Make sure the user is logged in before inserting a task
    if (! this.userId) {
      throw new Meteor.Error('not-authorized');
    }

    Tasks.insert({
      text,
      createdAt: new Date(),
      owner: this.userId,
      username: Meteor.users.findOne(this.userId).username,
    });
  },
  'tasks.remove'(taskId) {
    check(taskId, String);

    // 삭제 조건 추가
    const task = Tasks.findOne(taskId);
    if (task.private && task.owner !== this.userId) {
      // If the task is private, make sure only the owner can delete it
      throw new Meteor.Error('not-authorized');
    }


    Tasks.remove(taskId);
  },
  'tasks.setChecked'(taskId, setChecked) {
    check(taskId, String);
    check(setChecked, Boolean);

    // 체크 박스 조건 추가
    const task = Tasks.findOne(taskId);
    if (task.private && task.owner !== this.userId) {
      // If the task is private, make sure only the owner can check it off
      throw new Meteor.Error('not-authorized');
    }


    Tasks.update(taskId, { $set: { checked: setChecked } });
  },

  //  Method 추가
  'tasks.setPrivate'(taskId, setToPrivate) {
  check(taskId, String);
  check(setToPrivate, Boolean);

  const task = Tasks.findOne(taskId);

  // Make sure only the task owner can make a task private
  if (task.owner !== this.userId) {
    throw new Meteor.Error('not-authorized');
  }

  Tasks.update(taskId, { $set: { private: setToPrivate } });
},
});
```
***
완료!