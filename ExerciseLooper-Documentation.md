Welcome to the official documentation of our own version of ExerciseLooper for the module MAW

## Conceptual Data Model
![ExerciseLooper CDM](https://github.com/CPNV-ES/MAW1-LpoVicYan/blob/main/conception/MCD.png)

## Logical Data Model
![ExerciseLooper LDM](https://github.com/CPNV-ES/MAW1-LpoVicYan/blob/main/conception/MLD.png)
## Building the environment

### Prerequisites

* PHP - minimum version 8.1.9
  * You will need to edit the **php.ini** file in order to activate the extension `extension=pdo_mysql`.

* MySQL or MariaDb
  * You will need the last version of MySQL or MariaDb in order to create the database in your local environment.
  * Our [database script](https://github.com/CPNV-ES/MAW1-LpoVicYan/blob/main/conception/exercicelooper.sql) is located in the **conception folder**.

* Composer
  * You will need to it to install the repository dependencies.
  * You can get it from their [website](https://getcomposer.org/)

* IDE or text editor of your choice
  * During the project development, our team choice was Visual Studio Code with PHP extensions but you can use an IDE like PHP Storm.


### Build procedure
1. Get the [repository](https://github.com/CPNV-ES/MAW1-LpoVicYan) from GitHub.
   * Download as a zip or `git clone https://github.com/CPNV-ES/MAW1-LpoVicYan.git` in a terminal (You need to have Git in your computer to do this).

2. If not done yet, execute the database script to create the database
   * As mentioned in [Prerequisites](#Prerequisites) section.

3. From your terminal based in the repository, execute the following command to install the repository dependencies.
   ```bash
   Composer install
   ```

4. Edit `.const.php.example` file in **src/models** folder with your own database credentials and save it as `.const.php`

5. From your terminal based in the repository, execute the following command to initiate a local PHP server.
   ```bash
   php -S localhost:8000 -t public
   ```
6. Open the [http://localhost:8080](http://localhost:8080) from your browser


