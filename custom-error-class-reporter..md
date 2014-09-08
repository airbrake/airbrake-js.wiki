You can report custom error class like this:

```
# Create JS-like exception.
err = {name: "err class", message: "err msg"}
# Report exception.
Airbrake.push(err)
But to get meaningful backtrace you have to use try/catch
```

```
try
do() catch err
Airbrake.push(err)
```