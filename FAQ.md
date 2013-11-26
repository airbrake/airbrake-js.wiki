**How can I do to have the referrer of a js error? **

The newest version of the notifier just added automatic inclusion of `document.location` to the error context under the `url` field. 

If this features isn't on the cdn yet, you can easily add this info to your error reports manually right now. Just use a call like this:

````
Aibrake.addContext({ url: document.location });
````

If your app uses the pushState API to change the document url programmatically you can include the context information with each error report.

````
try {
  // My problematic code
} catch(er) {
  Airbrake.push({ error: er, context: { url: document.location } });
}
````