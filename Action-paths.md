Map of all paths that Catalyst will treat as actions. (Doesn't count static pages and resources, etc.)

## No authentication needed

* __/comp/$YEAR/__

    A page listing all the entries of the given comp year (a 4-digit number).
    
* __/comp/current__

    When a comp is active, this is effectively an alias to the most recent comp.
    Otherwise, do something else. (Redirect to /? To a "Comp hasn't started yet!" page?)

* __/auth/login__

    A login page.
    
* __/auth/logout__

    Logs out any logged-in user, and redirects to /.

* __/auth/request_password_reset__

    A forgot-my-password form.
    
* __/auth/reset_password__

    The destination of a mailed forgot-my-password URL. Offers entry of a new password.

* __/auth/create__

    New-account creation form.

## User must be an active-comp author    

* __/author/entry/add__

    Add a new entry to the active comp.
    
* __/author/entry/$ENTRY_ID/edit__

    Update or delete an existing entry in the active comp.
    
* __/author/prize__

    If it's the logged-in user's turn to pick a prize, let them do so.
    Otherwise, direct them elsewhere (with a "wait-your-turn" error message).

* __/author/vote__

    Voting ballot for the authors-only "Miss Congeniality" award.

## User must exist and _not_ be an active-comp author

(Perhaps we can redirect confused authors to the Miss Congeniality action...)

* __/vote/__

    A voting ballot for the current active comp. (If no comp's active, redirects to /.)

## Special URLs

* Dan's federated-login thing