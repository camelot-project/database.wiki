 1. Go to the Heroku website upload data form: http://camelot-project.herokuapp.com/upload_form.

 2. Select a file on your local system and hit submit.

 3. Enter the information. Note this now requires an ADS link or DOI to a refereed paper and an email address. Hit submit. Note that there is a known "feature" that the submit button may not be clickable. You can hopefully fix this by clicking back into the FirstnameLastname text selection box and out again.

 4. If this has worked properly, you should get a nice shiny plot containing the data and the parsed table. It would be good to check these carefully to check for any mistakes in selecting columns, unit conversions not working properly etc. You will also get some messages for the branches that have been created. If this has not worked, please enter an issue describing what you did and what went wrong in the database section, here: https://github.com/camelot-project/database/issues. There is an example here: https://github.com/camelot-project/database/issues/79.

 5. If all went well, a branch should have been created and a pull request generated here: https://github.com/camelot-project/database/pulls. Click on the appropriate pull request. Go to the tab name "files changed" and check the changes (red=deleted, green=added) in the file "merged_table.ipac" make sense. If the changes look good, merge this pull request and delete the branch. If the changes to "merged_table.ipac" are not correct, or you spot an issue with formatting etc, you will need to delete the branch and report an issue as above. Please also leave a comment on the branch.

 6. If merging and deleting the branch goes OK, the new file "merged_table.ipac" should now have the new data added and you are done. Nice! At the moment, changes are not immediately implemented on Heroku, so you will not see the new data in the query form (http://camelot-project.herokuapp.com/query_form) until someone has made a manual update.

 7. Please then check off the data you have uploaded here: https://github.com/camelot-project/database/wiki/Alpha-testing-of-uploading-to-database.