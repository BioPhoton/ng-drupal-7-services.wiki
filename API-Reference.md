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
    var retrievePromis = CommentResource.retrieve({cid:1});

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

```javascript
  angular
    .module('myApp', ['d7-services.resources.comment', 'd7-services.commons'])
    .controller('CommentController',CommentController)
    .controller('OtherController',OtherController);

  /////
  
  CommentController.$inject = ['CommentResource', 'CommentChannel'];
  function CommentController(CommentResource){
    var commentCreateData = {subject : "Text here", 
		             comment_body : DrupalHelperService.structureField({'value' : "Text here"})
                            };

    var createPromise = CommentResource.create(commentCreateData);

    createPromise
      .then(
        function(data) { console.log(data);  },
        function(error) { console.log(error); }
      );
  };

  OtherController.$inject = ['CommentChannel'];
  function OtherController(CommentChannel){
    CommentChannel.subCreateConfirmed($scope, function(data){ console.log(data); });
    CommentChannel.subCreateFailed($scope, function(error){ console.log(error); });
  };
```

### Update

```javascript
  angular
    .module('myApp', ['d7-services.resources.comment', 'd7-services.commons'])
    .controller('CommentController',CommentController)
    .controller('OtherController',OtherController);

  /////
  
  CommentController.$inject = ['CommentResource', 'CommentChannel'];
  function CommentController(CommentResource){
    var commentUpdateData = {cid:1
                             subject : "Text here", 
		             comment_body : DrupalHelperService.structureField({'value' : "Text here"})
                            };

    var updatePromise = CommentResource.update(commentCreateData);

    updatePromise
      .then(
        function(data) { console.log(data);  },
        function(error) { console.log(error); }
      );
  };

  OtherController.$inject = ['CommentChannel'];
  function OtherController(CommentChannel){
    CommentChannel.subCreateConfirmed($scope, function(data){ console.log(data); });
    CommentChannel.subCreateFailed($scope, function(error){ console.log(error); });
  };
```

### Delete

```javascript
  angular
    .module('myApp', ['d7-services.resources.comment'])
    .controller('CommentController',CommentController)
    .controller('OtherController',OtherController);

  /////
  
  CommentController.$inject = ['CommentResource', 'CommentChannel'];
  function CommentController(CommentResource){
    var deletePromise = CommentResource.delete({cid:1});

    deletePromise
      .then(
        function(data) { console.log(data);  },
        function(error) { console.log(error); }
      );
  };

  OtherController.$inject = ['CommentChannel'];
  function OtherController(CommentChannel){
    CommentChannel.subDeleteConfirmed($scope, function(data){ console.log(data); });
    CommentChannel.subDeleteFailed($scope, function(error){ console.log(error); });
  };
```

### Index

```javascript
  angular
    .module('myApp', ['d7-services.resources.comment'])
    .controller('CommentController',CommentController)
    .controller('OtherController',OtherController);

  /////
  
  CommentController.$inject = ['CommentResource', 'CommentChannel'];
  function CommentController(CommentResource){
    var indexPromise = CommentResource.index();

    indexPromise
      .then(
        function(data) { console.log(data);  },
        function(error) { console.log(error); }
      );
  };

  OtherController.$inject = ['CommentChannel'];
  function OtherController(CommentChannel){
    CommentChannel.subIndexConfirmed($scope, function(data){ console.log(data); });
    CommentChannel.subIndexFailed($scope, function(error){ console.log(error); });
  };
```

### CountAll

```javascript
  angular
    .module('myApp', ['d7-services.resources.comment'])
    .controller('CommentController',CommentController)
    .controller('OtherController',OtherController);

  /////
  
  CommentController.$inject = ['CommentResource', 'CommentChannel'];
  function CommentController(CommentResource){
    var countAllPromise = CommentResource.countAll({cid:1});

    countAllPromise
      .then(
        function(data) { console.log(data);  },
        function(error) { console.log(error); }
      );
  };

  OtherController.$inject = ['CommentChannel'];
  function OtherController(CommentChannel){
    CommentChannel.subCountAllConfirmed($scope, function(data){ console.log(data); });
    CommentChannel.subCountAllFailed($scope, function(error){ console.log(error); });
  };
```

### CountNew

```javascript
  angular
    .module('myApp', ['d7-services.resources.comment'])
    .controller('CommentController',CommentController)
    .controller('OtherController',OtherController);

  /////
  
  CommentController.$inject = ['CommentResource', 'CommentChannel'];
  function CommentController(CommentResource){
    var countNewPromise = CommentResource.countNew({cid:1});

    countNewPromise
      .then(
        function(data) { console.log(data);  },
        function(error) { console.log(error); }
      );
  };

  OtherController.$inject = ['CommentChannel'];
  function OtherController(CommentChannel){
    CommentChannel.subCountNewConfirmed($scope, function(data){ console.log(data); });
    CommentChannel.subCountNewFailed($scope, function(error){ console.log(error); });
  };
```
