# Users

## Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
* When I enter invalid data on the sign-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.

## Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.


## Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to `/`.
      * So that I can easily log out to keep my information secure.

# Workspaces

## Creating Workspaces

* As a logged in user, I want to be able to:
  * When I'm on `/:username/boards` (home page for logged in user)
    * Create a new workspace
      * So that I can invite my peers to the workspace to create and collaborate across boards


## View workspaces
* As a logged in user, I want to be able to:
  * When I'm on `/:username/boards`
    * View all of my workspaces and boards
  * When I'm on `/:workspace/home`
    * View a specific workspace

## Updating Workspaces

* As a logged in user and owner of a workspace, I want to be able to:
  * When I'm on `/:workspace/home`
    * I can edit my workspace's name or members
      * So I can keep my workspace team up-to-date

## Deleting Workspaces

* As a logged in user and owner of a workspace, I want to be able to:
  * When I'm on `/:workspace/home`
    * Delete my workspaces
      * So I can remove workspaces that are no longer needed

# Boards

## Create Boards

* As a logged in user and member of a workspace, I want to be able to:
  * When I'm on `/workspace/home` or `/:username/boards`
      * Add a board to a workspace
        * So that I can start a theme or topic to work on in the newly created board

## View Boards

* As a logged in user and member of a workspace, I want to be able to:
  * When I'm on `/b/:boardId/:boardname` or `/b/:boardId`
      * View a specific board
        * So I can see information about a specific board and its stacks

## Edit Boards

* As a logged in user and member of a workspace, I want to be able to:
  * When I'm on `/b/:boardId/:boardname` or `/b/:boardId`
      * Edit a specific board's name
        * So I can keep the board's name up-to-date with its theme

## Deleting Boards

* As a logged in user and member of a workspace, I want to be able to:
  * When I'm on `/workspace/home` or `/:username/boards`
      * Delete a board 
        * So I can clean up my workspace


# Stacks

## Create Stacks

* As a logged in user and member of a workspace, I want to be able to:
  * When I'm on `/b/:boardId/:boardname` or `/b/:boardId`
      * Add a stack to a board
        * So that I can organize steps or topics in the board

## View Stacks

* As a logged in user and member of a workspace, I want to be able to:
  * When I'm on `/b/:boardId/:boardname` or `/b/:boardId`
      * View all stacks that belong to a specific board
        * So that at a glance I can see where cards are for each stack

## Edit stacks

* As a logged in user and member of a workspace, I want to be able to:
  * When I'm on `/b/:boardId/:boardname` or `/b/:boardId`
      * Edit a specific stack's name
        * So I can make sure the stack's name matches the step or topic it represents currently
      * Edit the stack order
        * So I can make sure the stacks are in an order that makes sense to the theme or steps for the project

## Deleting Stacks

* As a logged in user and member of a workspace, I want to be able to:
  * When I'm on `/workspace/home` or `/:username/boards`
      * Delete a stack
        * So I can clean up my workspace or remove stacks created by accident

# Cards

## Create Cards
* As a logged in user and member of a workspace, I want to be able to:
  * When I'm on `/workspace/home` or `/:username/boards`
      * Add a card to a stack
        * So that I can denote a sub-step for the stack's step or theme

## View Cards

* As a logged in user and member of a workspace, I want to be able to:
  * When I'm on `/b/:boardId/:boardname` or `/b/:boardId`
      * View all cards for all stacks
        * So that at a glance I can see where cards are for each stack

## Edit Cards

* As a logged in user and member of a workspace, I want to be able to:
  * When I'm on `/c/:cardId/:cardname/` or `/b/:cardId/`
      * Edit a card's name or description
        * So I can keep the card's information up-to-date
  * When I'm on `/b/:boardId/:boardname` or `/b/:boardId`
      * Quick edit a any card's name
        * So I can keep the card's name up-to-date without having to open it fully
      * Edit a card's specific order in the stack
        * So I can make sure the cards are in the correct order according to sub-step
      * Edit a card's stack (move between stacks)
        * So I can make sure the cards are in the correct stack to show progress in the steps

## Deleting Cards

* As a logged in user and member of a workspace, I want to be able to:
  * When I'm on `/c/:cardId/:cardname/` or `/b/:cardId/`
      * Delete a card
        * So I can clean up my stacks of cards that are no longer relevant or needed
  * When I'm on `/b/:boardId/:boardname` or `/b/:boardId`
      * Access a quick delete a card menu
        * So I can clean up my stacks of cards that are no longer relevant or needed