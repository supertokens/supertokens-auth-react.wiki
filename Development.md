# React testing application

All the library source code lives in `lib/ts`. In order to work on new features or modify existing ones, it is a good idea to start the test application by running:

```
npm run start
```

This will run the static test application on http://localhost:3031

The test application entry point is `test/react-test-app/src/App.js`. 
It contains a NavBar that can be used to view different configuration of the widget:

* http://localhost:3031/auth?router=no-router => Base widget without using `react-router-dom` for routing.
* http://localhost:3031/auth => Base widget using `react-router-dom` for routing.
* http://localhost:3031/auth?theme=dark => Base widget with dark theme.
* http://localhost:3031/custom-supertokens-login => Custom route
* http://localhost:3031/dashboard => Uses `SuperTokens.doesSessionExist` to verify that a session exists, redirects to `websiteBasePath` (/auth) if there are no sessions.
* http://localhost:3031/custom/auth => Uses custom props `onHandleSuccess`, `doesSessionExist`, `onHandleForgotPasswordClicked`, `onCallSignUpAPI` for a custom frontend only signin/signup. **This is useful for testing purpose, be careful when modifying this part, see the Testing Wiki**
* http://localhost/custom-theme => Custom theme used only to document making your own frontend section in the docs.


To watch `lib/ts` files changes, run in a new terminal:

```
npm run watch
```

# Node server

Sometimes, you will need server interactions to test your changes.
First start supertokens core (See Contributing guidelines to setup the core if not already done)

```
cd ../supertokens-root
./startTestingEnv --wait
```

In a new terminal, run 

```
npm run server
```

which will run the `test/server/index.js` nodejs application.

# Linter

We are using `eslint` for this application.

```
npm run lint
```

The linter accepts no errors! It is run by the pre-commit hook. Make sure to read the contributing guidelines from this repo to setup to pre-commit hook.

Linter rules `./lib/ts/.eslintrc.js:
ESLint rules base was generated using legacy tslint file. It runs on `lib/ts/**/*.ts` and `lib/ts/**/*.tsx`.
 - No `console.log` => use only for debugging, if you leave logs on purpose, use `console.info`.
 - No `any` types, except in the form fields `**/validators.ts` files.
 - No unused imports. Exception made for "React" and "jsx", which are used under the hoods even if not referenced directly in the files. Search for `"varsIgnorePattern": "^React$|^jsx$"` in `lib/ts/.eslintrc.js` file for more info.


**Notes:**
 - The `react-test-app` linter has been disabled for the test application because it was clashing with the linter from the library.



# Conflicting libraries

There is an issue with conflicting libraries when running the test application locally.

**TL;DR: If you ever run into an error along the lines of "This issue happens when multiple instances of the same library are present" after adding a new dependency, make sure to add it to the `startTestApp` `mvClashingNodeModulesToTmp` and `moveBackNodeModules` functions.**

Once you've cloned `supertokens-auth-react` and finished the setup (npm install in root and in test app), here is what you should have:

```
.
├── package.json
├── lib
├── node_modules
│   ├── react (Peer dependency)
│   ├── react-router-dom (Optional Dependency)
│   ├── react-dom (Optional Dependency)
│   ├── es-lint (Dev Dependency)
│   ├── ...Non conflicting dependencies
├── test
│   ├── react-test-app
│   │   ├── src
│   │   ├── package.json
│   │   ├── node_modules
│   │   │   ├── react
│   │   │   ├── react-router-dom
│   │   │   ├── supertokens-auth-react ====> Link to ../../../
```

When installed from npm registry or github, `npm` will check if `supertokens-auth-react` dependencies are resolved and link to the appropriate packages from within the `react-test-app` folder, or install them. In our case, since we are simply linking to `../../..` which already has installed dependencies, npm simply consider that `supertokens-auth-react` dependencies are sorted and continues its works.
The problem comes in when navigating the app, there are multiple instances of React library that do not communicate with each other and the testing app starts to crash.

This problem is solved by appending a `-tmp` to all clashing dependencies from the root `node_modules` folder before running the test application, hence reproducing a production environment.
This is what `mvClashingNodeModulesToTmp` method from `./startTestApp` script does (the script is run by `npm run start`).

When stopping the application, the script catches the SIGKILL event (using `trap` bash command) and runs `moveBackNodeModules` function to remove the extra `-tmp`.
