## With no automated import of autocomplete data

Note: This page deploys to test environment

1. Run an import using [journalcheckertool's](https://github.com/CottageLabs/journalcheckertool) [importer](https://github.com/CottageLabs/journalcheckertool/tree/master/Importer)

    * Create a virtual environment ( (for the first time) and activate

        ```
        git clone https://github.com/CottageLabs/journalcheckertool.git
        python3 -m venv ~/jct
        source ~/jct/bin/activate
        ```

    * Install packages

        ```
        cd journalcheckertool/Importer
        pip install --upgrade -r requirements.txt	
        # pip install . 
        # not doing this anymore because importer needs to be run from the current location and not the venv
        ```

    * Modify the [elasticsearch endpoint](https://github.com/CottageLabs/journalcheckertool/blob/master/Importer/jctdata/settings.py#L65) in [jctdata/settings.py](https://github.com/CottageLabs/journalcheckertool/blob/master/Importer/jctdata/settings.py), if needed

    * Build the indexing data for journal and institution autocomplete

        ```
        python jctdata/jct.py
        ```

    * Index the journal autocomplete data

        ```
        python jctdata/index.py jac -s dev
        ```

    * Index the institution autocomplete data

        ```
        python jctdata/index.py iac -s dev
        ```

2. Run the API

    * Check the values in settings.py

    * Install packages, if needed

      ```
      cd journalcheckertool/api
      meteor npm install
      ```

    * Open the screen session, if one is running

      ```
      screen -ls
      screen -r 113456 # for example
      # or 
      screen -d -r 113456 # if it is already attached
      ```

    * If meteor is not started, or it hasn't restarted, start it

      ```
      cd journalcheckertool/api
      MONGO_URL="http://nowhere" && meteor --port 3002 --settings settings.json
      ```

    * Import journal data

      https://api.jct.cottagelabs.com/funder?refresh=true

      https://api.jct2.cottagelabs.com/funder?refresh=true

    * Import the new funder configurations from funderdb

      https://api.jct.cottagelabs.com/funder_config/import

      https://api.jct2.cottagelabs.com/funder_config/import

    * Import the new funder language files from funderdb

      https://api.jct.cottagelabs.com/funder_language/import

      https://api.jct2.cottagelabs.com/funder_language/import

    * Run the importer

      https://api.jct.cottagelabs.com/import?refresh=true

      https://api.jct2.cottagelabs.com/import?refresh=true

    * Run the tests

      https://api.jct.cottagelabs.com/test

      https://api.jct2.cottagelabs.com/test

3. Run the UI

   * Checkout code for the relevant branch for [jct](https://github.com/CottageLabs/jct) UI

   * Publish the pages

     ```
     cd journalcheckertool/ui
     hugo --environment staging 
     rm -r ./public/_sass 
     rm -r ./public/_includes
     ```

   * Restart nginx

     ```
     sudo systemctl restart nginx
     ```

   * Check the UI is working as expected

