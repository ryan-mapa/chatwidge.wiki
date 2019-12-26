# Design

- Widget lives in bottom left and expands when button is clicked or hotkey (TBD)
- Exists as open sidebar which tabs out chat window (Positioned as overlay)  

## Sidebar structure
- workspaces left
- list of channels + dms


# Front End

- React + Redux
- how to add styles?

- lib takes take config obj (includes user)
- on mount fire api call to log in user
- register app and give api key to enable app to auth user

# Backend
- new token assigned on login?
- workspace tied to app?
 - can sign in to multiple app spaces?


## Schema considerations
- user account? Oauth through widget?
- user has identifier + session token (jwt?)
