You can report custom error class like this:

```javascript
# Create JS-like exception.
err = {name: "err class", message: "err msg"}
# Report exception.
Airbrake.push(err)
```
However, if you want to get a meaningful backtrace, you have to use try/catch


```javascript
try
do() catch err
Airbrake.push(err)
```