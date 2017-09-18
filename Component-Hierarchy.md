# React Component Hierarchy

## Functional Component Hierarchy
+ `Root`
  + `App`
    + `NavBar`
    + `MainPage`
    + `Footer`

## NavBar
+ `NavBar`
  + Components:
    + `SessionButtonsContainer` + `SessionButtons`
      + State: `session`

    + `ProjectsSearchIndexContainer` + `ProjectsSearchIndex`
      + Route: `/#/explore/:search_query`
      + State: `ui`
      + Components:
        + `ProjectsSearchIndexItem`
        + State: none (will be made with separate ajax)

**Note:** All other components are rendered inside of `MainPage`

## Projects
+ `ProjectIndexContainer` + `ProjectIndex`
  + Route: `/#/`
  + State: `projects`, `users`
  + Components:
      + `ProjectIndexItem`
        + State: `projects[:id]`, `users[:id]`, `ui`

+ `CommentsContainer` + `CommentsIndex`
  + Route: `/#/projects/:project_name`
  + State: `projects`, `comments`, `user`
  + Components:
    + `CommentsIndexItem`
      + State: `comments[:id]`, `users[:id]`, `projects[:id]`, `ui`

+ `ProjectShowContainer` + `ProjectShow`
  + Route: `/#/projects/:project_name`
  + State: `projects[:id]`, `users[:id]`, `ui`

+ `StepShowContainer` + `StepShow`
  + Route: `/#/projects/:project_name`
  + State: `projects[:id]`, `users[:id]`, `steps`, `ui`

+ `ProjectFormContainer` + `ProjectForm`
  + Route: `/#/projects/new`
  + State:`errors.chirpForm`

## Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` and `/#/signup`
  + State: `errors.login`
