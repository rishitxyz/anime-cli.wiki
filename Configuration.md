# anime-cli: Configuration

- **anime-cli** has its own configuration file for unix based systems. This file can be found in `~/.config/configstore/@genzyy/anime-cli.json`.

- Now its not necessary that you need to go and edit this config file everytime you want to change something, you can do that in the terminal itself.

## Parameters / Flags

- `setLimit`
    - While searching for a title, you might get loads of results and other anime titles. To limit those results, you can use this flag and pass a number after it which is the limit of the results that you want to set, and it will only show those many results.
     ```bash
    anime-cli setLimit true <number-of-results-to-show>
    ```

    - To remove the limit, run
    ```bash
    anime-cli setLimit false
    ```
    
    - To temporary add the limits to the fetching results, run
    ```bash
    anime-cli <search-term> <number-of-results-to-be-fetched>
    ```

- `showScore`
    - **anime-cli** can also show the score of the anime title, that means how much the reviews have rated it and based on that you can decide whether you want to watch it or not.
    - To set it run,
    ```bash
    anime-cli showScore true
    ```

    - To remove it when fetching results, run the command
    ```bash
    anime-cli showScore false
    ```

- `showYear`
    - **anime-cli** also supports showing starting year of the anime. To display this run,
    ```bash
    anime-cli showYear true
    ```

    - To unset it, run the following
    ```bash
    anime-cli showYear false
    ```