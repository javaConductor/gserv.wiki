
## gServ Glossary

- **Server Instance** - An HTTP server instance which listens on a specified port and responds to request based on its configuration.
- **Server Config** - The config encapsulates any resources, actions, filters, and plugins.
- **Resources** - Resources define actions for a particular root path (eg. /books) and its sub-resources (eg. /books/bestSellers).
- **Action** - HTTP request handler for a particular path/query/method combination.
- **Action Path** - Path portion of the action which is matched against the in-coming request. 
- **Action Path Variable** - A dynamic portion of the action path.  Variables are defined by prefixing a sub-path with a colon.  Example: "/account/:acctId/transactions/:startDate/:endDate" contains 3 variables: 'acctId', 'startDate','endDate'
- **Action Function** - Closure which is called when the action is matched to an in-coming request. This closure is passed each action path variable in the order of definition.

