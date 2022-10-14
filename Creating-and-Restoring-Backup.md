### Explanation ###
GIAMedia has ignore files that will prevent this data from entering github (for security and reasons?)

### Step 1. Create Backups ###
Version control does not maintain the data contained within the content management system. In order to fully backup a repository, you will need to create a package with all of the SQL data. This can be one by creating these files to restore your functional but essentially empty site running. There are three compressed files that form the backup packet:

    drupal_db_dump_sql.gz
    drupal_web_backup.tar.gz
    drupal_private_backup.tar.gz
### Step 2. Restore Data ###
The first two are the most important. The “db_dump” contains a backup of the GIAMedia site’s database. The “web_backup” contains an archive of the GIAMedia’s site software and configuration files. Although, the provisioning steps completed so far have put most of the software in place, some of the configuration customizations required would have to be reapplied (see “Full Details” below) but can be restored more quickly using this file. Download the backup files and store them in the giamedia/backups folder.

Connect to a shell in the VM (vagrant ssh) and using the command line with the giamedia folder as your current working directory, run the following commands:

    sudo chmod -R u+w web
    rm -r web
    tar zxvf backups/drupal_web_backup.tar.gz

    drush sql:drop -y
    drush sql:query --file=/var/www/drupalvm/giamedia/backups/drupal_db_dump_sql.gz

    sudo chmod -R u+w private
    rm -r private
    tar zxvf backups/drupal_private_backup.tar.gz

    composer install --no-dev
    drush updatedb

Now that this is completed, you can check out your site again and see the GIAMedia demo. 