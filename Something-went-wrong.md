It may happen to be lost in the system, or have did something wrong , or even to have an error without understanding the origin .
This guide line will explain the steps to do to solve in an optimal time all your bugs.

### 1- Common mistakes

**Type**: no css display, your url contain `/public ` <br >
**Resolution**:

The error come probably from the installation, verify that all prerequisites are installed and the installation went without error.

**Type**: `Erreur 404 (Not Found): GET api/directories/`, and accessing the URL via the folder `/public` <br >
**Resolution**:

The problem come from Apache or Nginx , you always have to access to Cakebox without seeing the `/public` in the url . 
Check you have properly configured Apache [script](https://github.com/Cakebox/Cakebox-light/tree/master/scripts) corresponding to your apache version. For nginx go to [example conf nginx](https://github.com/Cakebox/Cakebox-light/tree/master/webconf-example)

**Type**: `API is unreachable on /api/file/info/` <br >
**Resolution**:

Check your configuration file [configuration](https://github.com/Cakebox/Cakebox-light/blob/master/config/default.php.dist), fome fields are missing.

**Type**: `Erreur 500 ...` <br >
**Resolution**:

Check Cakebox can read the file on the directory. If Apache does not have rights to read the file and scan sub folder, Cakebox released a 500 error .

**Type**: The archives are not deleted <br >
**Resolution**:

Again, often of a write issue on file.

Show differents errors messages, open browser's console:

* Google Chrome: Show > Options for developer > Console JavaScript
* Firefox: Tools > Developer > Console web

 