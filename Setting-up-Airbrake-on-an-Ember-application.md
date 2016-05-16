Assuming you've included Airbrake-js you can hook on Ember's onerror handler and push errors.

```javascript
Ember.onerror = function(err) { // any ember error
    Airbrake.push(err);
    //any other error handling
};
Ember.RSVP.configure('onerror',function(err){ // any promise error
    Airbrake.push(err);
    console.error(err.message);
    console.error(err.stack);
    //any other generic promise error handling
});
window.onerror = function(err){ // window general errors.
    Airbrake.push(err);
    //generic error handling that might not be Ember related.
};
```

