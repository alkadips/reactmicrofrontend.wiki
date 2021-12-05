****Micro frontends with Module Federation
Advantages: 
    1. Module federation allows a JavaScript application to dynamically run code from another bundle/build, on client and server.
    2. Applications based on Module federation are all bi-directional hosts
    3. We can easily share libraries, provide and dynamically load Web Components and route to web components using a wrapper
    4. It is not a Framework: Module Federation is a plugin that is added to Webpack. This gives you the freedom and flexibility to build your project the way you want
    5. It integrates components at Run-Time: You do not have to worry about deployments or dependencies of other microfrontends.
Disadvantages: 
    1.Support Webpack 5

Repo link: Module federation - https://github.com/praason/mfs




    ****Micro frontends with WEB Component
        
Advanategs:
    1.we have full freedom to use the stack to create our own components and still maintain interoperability.
    2.they can be used widely in a more diverse range of applications 
    3.they provide us a standard interface for defining new components. Web components have a standard way of creating components that use 
    HTML and DOM API that every other front end framework uses and a common way of receiving and sending data using props and events
Disdvantages:
    1.Limitations over Cross communication

Repo link: https://github.com/praason/mfs-wc - web component



    ****Micro frontends with Build-time integration
Advanategs:
    1.easy to deploy and You don’t need to spend a lot of effort organizing teams and the overall UI consistency also remains intact.
    2.the general data transfer to the browser reduces during the build phase.
    3.predictability and performance ara good.
    4.verified the app’s performance by running all the end-to-end tests before serving it
Disdvantages: 
    1.the increased dependency between the various frontend elements makes it increasingly difficult to keep the release pipelines independent of each other. 
    This runs the risk of you experiencing the same bottlenecks as the frontend monolith.



    Points to POC
    1. skip Single spa
    2. There is one old angular version app: if not possible to integrates app then can open hyperlink


    Expectation:
    1. Should compatible for both old and new modules
    2. Cross screen communication - currently not present but we could keep it open
    3. Container as a separate app and owin should run as per current functionality
    4. 




