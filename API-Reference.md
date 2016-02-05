# Resources

Available Modules:
  - d7-services.resources

## Comment Resource
Available Modules:
  - d7-services.resources.comment
  - d7-services.resources.comment.resourceConstant
  - d7-services.resources.comment.resource
  - d7-services.resources.comment.channelConstant
  - d7-services.resources.comment.channel

Available Components:
  - CommentResource
  - CommentResourceConstant
  - CommentChannel
  - CommentChannelConstant

### Retrieve
```javascript
  angular
    .module('myApp', ['d7-services.resources.comment'])
    .controller('CommentController',CommentController)
    .controller('OtherController',OtherController);

  /////
  
  CommentController.$inject = ['CommentResource', 'CommentChannel'];
  function CommentController(CommentResource){
    var retrievePromis = CommentResource.retrieve({nid:1});
    retrievePromis
      .then(
        function(data) { console.log(data);  },
        function(error) { console.log(error); }
      );
  };

  OtherController.$inject = ['CommentChannel'];
  function OtherController(CommentChannel){
    CommentChannel.subRetrieveConfirmed($scope, function(data){ console.log(data); });
    CommentChannel.subRetrieveFailed($scope, function(error){ console.log(error); });
  };
```

### Create
### Update
### Delete
### Index
### CountAll
### CountNew
### Retrieve
### Retrieve
