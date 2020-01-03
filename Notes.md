#### 1. [Initial Commit](https://github.com/mongkuen/Notes/commit/b65f15ee83d745c0779ad396b9a14cf5adbe6d0c)
#### 2. [CRA init](https://github.com/mongkuen/Notes/commit/09ec8161c3137a6927f6b3f2dac73ecfa5e9a6b4)
Initialized CRA with Typescript => I feel once you get used to building things in Typescript you get nervous building things without it. 

#### 3. [add Eslint/Prettier/Abs paths](https://github.com/mongkuen/Notes/commit/24f6502793a36523f15cd6773aab07b816846304)

A few things to me are almost always required - ESLint/Prettier/Absolute import paths

In fact I've written several GatsbyJS plugins to do just that. ([Eslint Plugin](https://github.com/mongkuen/gatsby-plugin-eslint), [Absolute import plugin](https://github.com/mongkuen/gatsby-plugin-root-import))

I'm not an expert at accessibility, but I like having `"plugin:jsx-a11y/recommended",` to get you a little closer to building an accessible internet.

#### 4. [Cleanup codestyle and structure](https://github.com/mongkuen/Notes/commit/f7e80766883eecea9b7cc8f31e74854a1b7d608f) 
Just moving files around

#### 5. [Notes fetching and display](https://github.com/mongkuen/Notes/commit/e593badafd320028bb7a569bc1529ba5041230e2)

**Backend**

Haven't really used GraphQL extensively. Only some modest work with Gatsby. Heard good things about Hasura, decided to play around with it. Deployed an instance onto Heroku to finish the backend

Backend schema pretty simple => `id`, `text`, `created_at`, `updated_at`

`due_notes` had additional field of requiring a due date. I think using UTC timestamps is just generally the smartest way to deal with time sensitive things. (not worrying if database datetime is using tz, or if it's in another tz than your other services, or if tz might have issues translating in the client) 

You only worry about converting Local Time to UTC timestamp, and vice versa. 

Hasura automatically provided GraphQL queries and CRUD mutations

NOTE: I am following backend/database conventions of using snake case for table/column names. Although I find this often conflicts with the linting rules on the frontend. This is a general irritation of mine

**Frontend**

Apollo Boost makes setting up client GraphQL pretty simple

Made interfaces for the queries in `src/queries.ts`. I prefer putting queries/api endpoints in a dedicated folder or file. But maybe it's more conventional to colocate components and queries together?

Follow docs to set up `ApolloProvider` on app root. All modifications SHOULD have loading/error states in the design (ie: spinners/progress for loading, button disables to prevent refetching, error toasts/messages on error/network issue) 

Components I generally put in their own folder as an `index` file. This makes it easier to co-locate styles, tests, or component specific helpers/services etc. 

If I need to test for something undefined, typically I like to make the explicit `=== undefined` comparison instead of testing for truthy/falsy values. Been bitten too many times with `0` and `''` being falsy. The new `??` operator looks very promising. 

#### 6. [Dynamic component config](https://github.com/mongkuen/Notes/commit/0263c3ef3f0ee669e25b62984a6983c765d9dff1)

Time to refactor Notes/DueNotes into their own components, and flesh out the `src/appConfig.ts` interfaces that specify the components for Display/Modal for each type of note. Added `name` property for a text label, and `dataSource` to point it at the right Hasura data table

Used `keys(appConfig)` where I can, to avoid hardcoding specific types of notes - instead iterating through all types of notes. 

Modal/Display components kept very simple at this point. Only testing out the `appConfig` works to dynamically render the correct components
