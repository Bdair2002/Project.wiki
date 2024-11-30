# Welcome to the Traveller Wiki!
This project is the final project of my internship program at Foothill solutions. This project aims to build a complete frontend web application that is used as a Travel and Hotel accommodation guide. The data is fetched from a backend server through api calls.

 
## Technologies and justifications: 
In this project I used **React** as the main library to write down the application, because it handles DOM manipulation very efficiently, without having to write tons of codes, which allows me to focus on the main features of this application and come out with the best possible performance.

I also used **Redux** with **Redux-Saga** to handle states in this project, Redux is a state management library to control states and avoid props drilling, it is very powerful and makes the application very robust. _Saga_ is a middleware library that is used to handle side effects and asynchronous calls, using it allows the application to fetch APIs and return promises without worrying about blocking other code from running.

I also used **ReduxToolKit Query (RTK Query)** to handle Admin features, I used a Data Grid from MUI to efficiently show and manipulate data for the admin. A global data grid component and multiple instances of it makes RTK a perfect choice here, React Query is a state management that is focused on server state, it makes fetching, caching and other server related operations much easier, it allows writing simple code without having to write alot of boilerplate code. RTK is very similar to React Query, it is built on top of React-Redux and React-Query, so using it here with Redux was efficient and easy to maintain.

I used **Jest** to unit test the utility methods and make sure they work in different use-cases. I also use **React Testing Library**, with **MSW** to test the Login page and SearchBar and make sure they work correctly.

I used **storybook** to test components and view them separately, making it much easier to reuse these components.

I used **Reselect** Library to optimize state selection, this works very well with Redux states, so that selector functions will not have to run at every re-render unless their inputs change.

