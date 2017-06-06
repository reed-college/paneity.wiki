**This does not work on master yet. This is just for the `message-board` branch**

This is how to set up the react compiler for local development. This is completely optional as the website will still run without it. However, you will need to do this if you want to modify any react files.
1. Install node. On a mac with brew it's `brew install node`. Other systems are listed [here](https://nodejs.org/en/download/package-manager/)
2. In the root directory of `paneity`, type `npm install`
3. Then type `npm install -g browserify`. You may need to do `sudo npm install -g browserify`
4. Try running `npm run build`. That will compile `/board/react/list.js` into `/board/static/list.js`