* The tool would run in two modes:
 * a one shot `track` mode that is used to:
   * search and filter bugzillas, github issues, pull requests to be tracked, and then sync all tracked bugs
    * untrack some entities
 * a `daemon` mode that is used to ensure all tracked entities are synced.

* the tool itself should not use its own database, and should rely on bugzilla keywords / github labels / trello labels to fetch the current state.
* The application will use a config file for ease of use:
 * [Example config file](https://github.com/vritant/trilla/wiki/example-configs)