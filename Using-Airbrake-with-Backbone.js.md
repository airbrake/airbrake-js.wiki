    ErrorHandlingModel = Backbone.Model.extend({
    
        initialize: function(attributes, options) {
            options || (options = {});
            this.bind("error", this.defaultErrorHandler);
            this.init && this.init(attributes, options);
        },
    
        defaultErrorHandler: function(model, error) {
            if (error.status == 401 || error.status == 403) {
                // trigger event or route to login here.
            }
        }
    
    });

    OtherModel = ErrorHandlingModel.extend({
    });