## Tech stack

The project will be implemented on MERN stack - [MySQL](https://www.mysql.com/) or [PostgreSQL](https://www.postgresql.org/), [Express.js](https://expressjs.com/), [React](https://reactjs.org/), [Node.js](https://nodejs.org/en/). 
We will use [multilayered architecture](https://en.wikipedia.org/wiki/Multitier_architecture) - [Next.js](https://nextjs.org/) and React on the frontend and Express REST API on the backend.  
The knowledge project should be [SEO](https://en.wikipedia.org/wiki/Search_engine_optimization)-friendly as much as possible. When users search specific keywords in popular search engines like Google, they should get our website page as a result, just like we get Wikipedia links in all search results. This goal will be impossible to achieve with a simple React SPA. Google can't scrape SPAs well. So we need [Server Side Rendering](https://blog.logrocket.com/why-you-should-render-react-on-the-server-side-a50507163b79/) and the best solution for this issue nowadays is Next.js. 

![MERN](https://www.educative.io/api/edpresso/shot/5266982947520512/image/6392882854363136)

## Front end

We will use popular React technologies:
* Next.js
* [React Hooks](https://reactjs.org/docs/hooks-reference.html)
* Functional components 
* [Redux](https://redux.js.org/) for global state management
* [Material-UI](https://material-ui.com/) as an UI framework
* [Axios](https://github.com/axios/axios) for communication with back end
* [Notistack](https://www.npmjs.com/package/notistack) for notifications.
* Make sure to use virtualization for long lists(like news feed) not to overload page with a lot of DOM elements.
* Use memoization where really needed (React.memo, PureComponent, useMemo, useCallback...),
* Include CRM and CMS integration.

## Back end

* [Mongoose ODM](https://mongoosejs.com/) to communicate with MongoDB database, create DB schema, add [methods](https://mongoosejs.com/docs/2.7.x/docs/methods-statics.html) to DB models, add [middlewares](https://mongoosejs.com/docs/middleware.html) (pre/post hooks), add pagination support for some endpoints, add validation plugins.
* Use [Express-validator](https://express-validator.github.io/docs/) to validate http request body, parameters, query parameters.
* Extensively use Express middlewares for authentication, user role checking, validation error handling. This will make architecture much simpler and easier to add new features.
* [JsonWebToken](https://www.npmjs.com/package/jsonwebtoken) for authentication.
* [Sendgrid](https://sendgrid.com/) to send emails.
* Follow all the industry standards for security (like not saving passwords but "salting" and hashing it with [bcryptjs](https://www.npmjs.com/package/bcryptjs)).
* We will store image files in [AWS S3](https://aws.amazon.com/s3/)  
* Include CRM and CMS integration.

## Mobile Application

We are going to have one code base for iOS and Android not to spend too much resources. [React Native](https://reactnative.dev/) is the best choice to build such cross-platform mobile apps.
* [react-native-elements](https://www.npmjs.com/package/react-native-elements) - the most popular React Native UI Toolkit.
* [React Hooks](https://reactjs.org/docs/hooks-reference.html)
* Functional components 
* [Redux](https://redux.js.org/) for global state management

## Testing
We will have all types of tests:
* Unit tests - We will use [Mocha](https://mochajs.org/) and [Chai](https://www.chaijs.com/) in backend, [Jest](https://jestjs.io/) in frontend. 
* Integration tests - [chai-http](https://www.chaijs.com/plugins/chai-http/)
* End-to-End tests - [Cypress](https://www.cypress.io/)