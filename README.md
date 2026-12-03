# breve89.github.io

Serves Google sign-in for [Iron & Ounces](https://breve89.github.io/iron-and-ounces/) from this site's own address.

`__/auth/` holds Firebase Authentication's helper pages, copied from the Firebase project `feiq-8bde3`. iPhone Safari blocks sign-in that runs on a different address than the app, so the app uses these instead. `.nojekyll` keeps GitHub Pages from hiding the `__` folder.

The root page sends visitors to the app.
