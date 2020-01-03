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

`due_notes` had additional field of requiring a due date. I think using UTC timestamps is just generally the smartest way to deal with time sensitive things. (not worrying if database datetime is using tz, or if it's in another tz than your other services, or if tz might have issues translating in the client). Also makes time comparison trivial with numerical operators.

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

#### 7. [Modal logic with store complete](https://github.com/mongkuen/Notes/commit/2ffe6b74a93941ac8b4eee88e305175c978402a5)

I've heard about Apollo's cache store. So I decided to see if it is worthwhile replacing redux with Apollo's local cache. (Verdict: I'm not fully convinced. I feel redux is great for UI presentation state that would be a little convoluted to put in Apollo's cache)

Initialized the cache values, created `setOpenModal` mutation and resolver. 
Instead of passing a boolean prop to modal for its open state, I chose to set the string of the config component as the currently open modal (`components/modals/modalStates`). This prevents invalid states such as somehow two modals being `true` and open at the same time. 

Adding a note sets the note type as the open modal string. Each modal's query reads the client cache. Close button sets cache to `'closed'`

No styling yet. Just text components that help visualize state changes. I typically like to reserve styling to the end. 

#### 8. [Add notes](https://github.com/mongkuen/Notes/commit/69997b82eeea1307109b299ced838a46ed7aad9f)
Hasura offers `insert_notes` mutation. Simply used that. 

After mutation happened, I refetched `ALL_NOTES`. This is not production ready because refetching `ALL_NOTES` on an update is not a scalable solution. Optimally I would get the return data from the mutation, read the local cache, edit the data, and write back to the cache. This is simply a decision made on a time crunch. 

Added some additional state for retries/errors. Front end validation for text field before button is enabled. 

#### 9. [Add due notes complete](https://github.com/mongkuen/Notes/commit/49bfa08b944f12d9b9bdcca92ae5a46eec48de19)
Same deal as above. 

Logic to help put due date 3 days into the future. Plus additional validation to error if you're setting a due date that is already in the past. 

#### 10. [Note delete complete](https://github.com/mongkuen/Notes/commit/8f35ea497e57bb439155eade7b18d49eca96822e)
This wasn't in the specs, but it felt wrong to have a reminder list with no way of clearing done reminders. 
Used simple alert confirm box for deletion. 

Also added button disabling in the modal when the request is loading to prevent double-fires. 

#### 11. [Delete due notes complete](https://github.com/mongkuen/Notes/commit/45369d07e624ee2b4bc3e00a8b4414c2ac45b05f)
Same deal as above.

#### 12. [Add some unit tests](https://github.com/mongkuen/Notes/commit/f9bc12f66146fe3a15ce8657a0892b0df26631c5)
Some simple unit tests. Not much to explain here. 

#### 13. => Styling
There's a lot of ways to skin this cat. For this project I just tried to make styles simple using vanilla css. I didn't was time configuring stylelint as styling doesn't seem to be the major focus of this exercise. 

I've tried things like CSS modules and styled-components. But I generally find them a little awkward and a little susceptible to footguns. But maybe that's just my lower familiarity. 

I prefer using Sass for my styling. I think Sass functions, css viewport selectors, and CSS calculations to cover 98% of real-world styling concerns. It's also more performant if styles do not have to be calculated at runtime. 

I like [Palantir's BlueprintJS style guidelines](https://github.com/palantir/blueprint/wiki/Coding-guidelines#sass). I.e. unambiguous class names, using nesting only when required so the intention is clear, prefixing classnames, avoiding tying HTML structure to CSS styles. 

Generally speaking the main point is to keep styling rules as simple as possible. Use classes mostly, don't overcomplicate rules and selectors. 

Each component is in a separate folder with their own css file. Then there are styles that are common to certain components, and you can group them together (say common modal styles), and have more special component-specific styles in co-located with their component. 