# Walkthrough   

### `follow.php` -
* This page does not show any output but it performs critical tasks when some links are clicked. Like.
* From the profile page, users can follow/unfollow other users. Adds a new row to the social table with the follower and followed username.


### `functions.php` -
* This page does not show any output but it performs critical tasks when some links are clicked. The functions performed are:
1. Checks if a user is logged in and is valid. If yes, redirects to the login page. Important to start the session in order to perform the check_login function. Use session_start(); in pages that you wish to use this function.
2. Generates a random 5 to 20-digit number that is to be used to generate dynamic userIDs
3. Sends an Email requesting verification of the account to the recipient.
4. Sends an Email with Reset Password Link.
5. Returns whether a user account is verified or not.
6. Sets a user account is verified or not.
7. Checks whether a user is active or not.
8. Sets a user account status as active and inactive.
9. Used to pass the datetime and return a printable and user-friendly datetime format D:M:Y H:M:AM/PM.
10. Get total mutual media count between two users.


### `header.php` -
* This page does not show any output but it performs critical tasks when some links are clicked. The function performed is:
* Sets the Header Navbar for all the pages.


### `logout.php` -
* This page does not show any output but it performs critical tasks when some links are clicked. The function performed is:
* Logs out the user. Redirects to the login page and clears the session.

### `search_users_ajax.php` -
* This page does not show any output but it performs critical tasks when some links are clicked. The function performed is:
*  Display data from the database Asynchronously on the search_users page.

### `delete_user_confirm.php` -
* This page does not show any output but it performs critical tasks when some links are clicked. The function performed is:
* Checks if a user has Logged IN and if so, Deletes the user data from the database.

### `reset_pass.php` -
* This page does not show any output but it performs critical tasks when some links are clicked. The function performed is:
* Upon Clicking the Link, user arrives to reset pass page and is asked to enter a new password. This page asks the User to Enter the New password. 
 * 1) send_reset_link.php (Sends the Reset Link) 
 * 2) reset_pass.php (Upon Clicking the Link, user arrives here and is asked to enter a new password
 * 3) submit_new.php (Logic to update the database with the new password)


### `send_reset_link.php` -
* This page does not show any output but it performs critical tasks when some links are clicked. The function performed is:
* Displays Single Input Field asking user to enter an Email to Recieve the Password Link On.
 * On Form Submission It checks if the Email Entered is Registered with WYDRN Service and pushes an email if yes. 
 * 1) send_reset_link.php (Sends the Reset Link)
 * 2) reset_pass.php (Upon Clicking the Link, user arrives here and is asked to enter a new password)
 * 3) submit_new.php (Logic to update the database with the new password)

### `verify.php` -
* This page does not show any output but it performs critical tasks when some links are clicked. The function performed is:
* Sends an email to the user with a link to view the form to reset their password.

### `WYDRN.php` -
* This page does not show any output but it performs critical tasks when some links are clicked. The functions performed are:
* Standardizes user input in proper format and inserts into the database. If all fields are empty, inserts nothing and displays appropriate message on the profile card
 * - If at least one of the fields is not empty, inserts into the database.
 * - Displays the latest data from the database on the profile page. 
 * - This is the main dependency of profile.php

### `clear.php` -
* This page does not show any output but it performs critical tasks when some links are clicked. The function performed is:
* Clears the users' profile page by inserting a blank row in the Database.

### `download_csv.php` -
* This page does not show any output but it performs critical tasks when some links are clicked. The function performed is:
* Programatically dumps the Database for the user into a CSV and prompts a download window so that CSV can be downloaded on local machine of the user.

### `upload_csv.php` -
* This page does not show any output but it performs critical tasks when some links are clicked. The function performed is:

### `login.php` -
![Screenshot (69)](https://user-images.githubusercontent.com/108669344/181469259-40d7ca0e-1ff4-4974-b122-8ae8efebeb1a.png)
* It is the Login page for the app and checks for the information provided by the user.
* The page uses POST request method to send the data from the user input to the server.
* It sends data to the users table in the database and checks for user_name and password in the database.
* The password encryption function used is B_CRYPT() and encodes it.
* The login button checks for the information and if correct redirects the user to the profile.php page.
* This page makes use of cookies for auto login for the user using the remember me option.
* The forgot password link redirects the user to send_reset_link.php page.
* The signup button redirects user to signup.php to create a new account.


### `signup.php` -
![signup](https://user-images.githubusercontent.com/68660002/181499400-45d9d485-3920-4b05-a154-eb811eb14caf.JPG)
* This page helps the user to create/ register as a new account.
* The page uses POST request method to send the data from the user input to the server.
* The data is submitted to the users table in the database.
* After creating the new account the user is redirected to the login.php page to log in into his account.

### `welcome.php` -
![Screenshot (75)](https://user-images.githubusercontent.com/108669344/181469448-6612af15-6f8c-42e4-844b-cffd73b0eb38.png)
* This page is used to make an entry to the diary of the user. It allows the user to add the current music he is listening to, the current book he is reading, the current tv show/ movie he is watched, or the current video game he played.
* It is mandatory to add at least 1 media in order to post it to the feed.
* The page uses POST request method to send the data from the user input to the server.
* The data is sent to the 'data' table
    1. Music is sent to 'album' and 'artist' column in the table.
    2. TV-Show is sent to 'tv' column and platform is sent to 'streaming' columns respectively. 
    3. Movies are sent to 'movie' column and date of release is submitted to 'year' column.
    4. Books information is saved in 'book' column and 'author' column.
* The submit button redirects user to profile.php page and saves the information and posts it to the feed.



### `feed.php` -
![Screenshot (74)](https://user-images.githubusercontent.com/108669344/181469127-6c954a93-1aa4-48ee-afd0-a450fc1a9575.png)
* It is the social feed page where the user will see all of his following user's activities.
* The data is requested from the database and uses the _GET function.
* The data is retrieved from the 'data' table.
* The user can click the username of any of his following user and he will be redirected to that particular user's page.

### `followers.php` -
![followers](https://user-images.githubusercontent.com/68660002/181499439-0fdbae52-1d5c-46ed-8993-1ff7c6d91f90.JPG)
* This page shows the followers of the selected user.
* The page uses GET request method to determine which user’s data is being fetched from the DB
* It retrieves the data from the 'social' table in the database.

### `following.php` -
![Screenshot (72)](https://user-images.githubusercontent.com/108669344/181469184-dc109834-7428-49c5-bca1-f15f8cafd74e.png)
* This page shows the list of people that a particular user is following.
* The page uses GET request method to determine which user’s data is being fetched from the DB
* The page fetches the data from the 'social' table in the database.

### `media_book.php` -
![Screenshot (83)](https://user-images.githubusercontent.com/108669344/181475924-bed40573-93c2-4a40-bdcc-ab519d84a93e.png)
* This page shows non-duplicate books logged by the user in a grid/gallery form. On hovering on an item the date of logging is displayed.
* A GET Request method is used on this page.
* The page makes use of the Google Books API.
* The data is fetched from the 'data' table.
* The user can sort the data on the basis of various parameters such as Added date(Newest to oldest or oldest to newest) Release date(Newest to oldest or oldest to Newest) and also alphabetically(A-Z or Z-A).

### `media_movie.php` -
![Screenshot (84)](https://user-images.githubusercontent.com/108669344/181475943-018f0466-dd41-42dc-91fb-8ac1cf9870c8.png)
* This page shows non-duplicate movies logged by the user in a grid/gallery form. On hovering on an item the date of logging is displayed.
* A GET Request method is used on this page.
* The page makes use of the TMDB(Television and Movie Database) API.
* The data is fetched from the 'data' table.
* The user can sort the data on the basis of various parameters such as Added date(Newest to oldest or oldest to newest) Release date(Newest to oldest or oldest to Newest) and also alphabetically(A-Z or Z-A).

### `media_music.php` -
![Screenshot (85)](https://user-images.githubusercontent.com/108669344/181476202-82e6232e-7157-434c-9aeb-b55287ebf3b7.png)
* This page shows non-duplicate music logged by the user in a grid/gallery form. On hovering on an item the date of logging is displayed.
* A GET Request method is used on this page.
* The page makes use of the Last.FM API.
* The data is fetched from the 'data' table.
* The user can sort the data on the basis of various parameters such as Added date(Newest to oldest or oldest to newest) Release date(Newest to oldest or oldest to Newest) and also alphabetically(A-Z or Z-A).

### `media_tv.php` -
![Screenshot (86)](https://user-images.githubusercontent.com/108669344/181476234-948cd68c-aef3-4d83-a1f9-7dbcb18856ea.png)
* This page shows non-duplicate tv shows logged by the user in a grid/gallery form. On hovering on an item the date of logging is displayed.
* A GET Request method is used on this page.
* The page makes use of the TMDB(Television and Movie Database) API.
* The data is fetched from the 'data' table.
* The user can sort the data on the basis of various parameters such as Added date(Newest to oldest or oldest to newest) Release date(Newest to oldest or oldest to Newest) and also alphabetically(A-Z or Z-A).

### `media_videogame.php` -
![Screenshot (87)](https://user-images.githubusercontent.com/108669344/181476305-569232dc-e1db-4f9a-9f93-29df43f4464a.png)
* This page shows non-duplicate video-games logged by the user in a grid/gallery form. On hovering on an item the date of logging is displayed.
* A GET Request method is used on this page.
* The page makes use of the RAWG API.
* The data is fetched from the 'data' table.

### `Browse/Books` - 
![book](https://user-images.githubusercontent.com/68660002/181501405-a4497041-3d22-4c63-bb13-2ccef3654ef7.JPG)
* This page is used to find information for any book searched by the user.
* The page makes use of the _GET function.
* The page makes use of the Google Books API.


### `Browse/Movies` -
![movie](https://user-images.githubusercontent.com/68660002/181501414-78cece88-3968-4e4a-b842-e9efe5ac7f30.JPG)
* This page is used to find information for any Movie searched by the user.
* The page makes use of the _GET function.
* The page makes use of the TMDB(Television and Movie Database) API.

### `Browse/TV` -
![tv](https://user-images.githubusercontent.com/68660002/181501471-5beb6851-2bca-4c75-8c44-d98cbe4d372d.JPG)
* This page is used to find information for any tv-show searched by the user.
* The page makes use of the _GET function.
* The page makes use of the TMDB(Television and Movie Database) API.

### `Browse/Albums` -
![album](https://user-images.githubusercontent.com/68660002/181501431-342cc569-82ff-4474-b753-bec1f1901e7f.JPG)
* This page is used to find information for any album/music searched by the user.
* The page makes use of the _GET function.
* The page makes use of the Last.FM API.

### `Browse/Videogames` -
![game](https://user-images.githubusercontent.com/68660002/181501546-1879ecc3-2722-4dca-8d91-45063a58d205.JPG)
* This page is used to find information for any video-game searched by the user.
* The page makes use of the _GET function.
* The page makes us of the RAWG API.

### `mutual_view.php` -
![mutual-view](https://user-images.githubusercontent.com/68660002/181499486-4c042f8a-2dfd-43a5-a81c-7adcdf770dd4.JPG)
* Music, books , movies, video games & TV Shows that are in common with other users can be seen on this page by the user. 
* User can arrive on this page by clicking the "mutual media" button on the profile of other users.
* This page uses _GET method.
* The data is fetched from the 'data' table


### `profile.php` -
![Screenshot (71)](https://user-images.githubusercontent.com/108669344/181469382-5c2dca2d-2eaa-4965-8a4b-06f0f70644d5.png)
* This page shows the profile of the user, and it checks if the user is logged in .It also shows the profile of the other user if the username is specified in the url.
* $SESSION is used to check whether the user is logged in. 
* The page uses _GET method to grab the user name from the database.
* This page also shows the total followers, following and media count of the user, by fetching the data from the 'data' table.
* Profile page of the other user displays the anchor tag  with the text "Follow" incase the user does not follow the other user.
* Also, profile page of the other user displays the anchor tag with the text "unfollow" incase the user already follows the other user.


### `search_users.php` -
![Screenshot (78)](https://user-images.githubusercontent.com/108669344/181476400-855bd89f-46a9-48fb-8fcd-cee7f4c56b4f.png)
* From this page user can search another users to follow and connect with.
* The page uses POST request method to send the data from the user input to the server.
* The results are fetched from the 'users' table and displayed.
* The page has function to sort the users on various parameters like most number of followers, most active user.

### `submit_new.php` -
![pass-forgor](https://user-images.githubusercontent.com/68660002/181499521-2a75702c-0052-453f-b3c6-e667ba9f3c85.JPG)
* The page displays single input field which requires user email address  to receive the Password reset  link on.
* On form submission it checks if the Email entered is registered with WYDRN Service and pushes an email if the Email is registered.
* The page uses POST request method to send the data from the user input to the server.
* To verify if the Email is registered with WYDRN service, data is fetched from  'users' table.

### `delete_user.php` -
![delete-account](https://user-images.githubusercontent.com/68660002/181499545-7ebfe07d-2922-4237-bb5f-ab0a7382cb25.JPG)
* Page asks user for the confirmation in order to delete the user's account.
* Also does the page warn user that once the account is deleted ,it cannot be undone.


### `diary.php` -
![Screenshot (80)](https://user-images.githubusercontent.com/108669344/181476451-817c06c2-7c94-4882-83f9-4a30fab3fc4e.png)
* The diary page show users a log of entries on WYDRN.
* Order in which the entries are shown is of most recent to last recent grouped by date. 
* The data is shown in a tabular manner. 
* This page also provides a convinience to the user by allowing them to filter the entries on the basis of their desired dates.
* The page uses POST request method to send the data from the user input to the server.
* After selecting a date and clicking on the "Filter by date" button user can eaisly access the entries of the selected date.
* The data displayed is fetched from the table 'data' in the database.
* Each page has a limit of displaying 10 entries only.
* Pagination is also added at the bottom of the page using gridcontainer, in order to show the pagination row and manual input box next to each other.

### `diary_date.php` -
![diary-date](https://user-images.githubusercontent.com/68660002/181499583-cbdbea76-b1ce-4b84-8301-193d8e6bba02.JPG)
* This page shows the filtered results after the user applies date filter in the diary.
* Data displayed in fetched from the 'data' table in the database. 
* The page uses POST request method to send the data from the user input (datepicker) to the server.

### `edit_profile.php` -
![Screenshot (81)](https://user-images.githubusercontent.com/108669344/181476493-f16d9710-da5f-4025-87ef-b0ec80803b47.png)
* User from this page can change/update profile picture and background banner.
* The page uses POST request method to send the data from the user input to the server.
* Accepted File formats are ".png, .jpg, .jpeg, image/png, image/jpg, image/jpeg, .gif".
* Maximum size is 1MB for profile picture and the background banner.
* User can click on "Update profile " button to update the selected file as a profile photo or background banner.
* "move_uploaded_file" function is used to move the profile picture into database, also "unlink()" function is used to delete the previous file from the database automatically.

### `import_export.php` -
![Screenshot (90)](https://user-images.githubusercontent.com/108669344/181505067-c9f6e353-9e8f-4459-9c74-3c900d677ac5.png)
* This page allows user to import/export data in csv and export as csv as well as a pdf.
* There are 3 seperate buttons:
   1) To import a csv
   2) To export a csv
   3) To export a pdf.

### `Exports/pdf.php` -
* This page does not show any output but it performs critical tasks when some links are clicked. The function performed is:
* Utility Export tool allowing the user to export the data to pdf in tabular format along with datetime and recorded activity from the databse. The user must be logged in to do so. 

### `Exports/csv_export.php` -
![Screenshot (91)](https://user-images.githubusercontent.com/108669344/183403343-e12e15c2-ffdb-441f-8f08-8b0c59d65c9f.png)
* This page shows tabular data of the users from the database.
* This Page makes use of the _GET function.

### `Exports/csv_import.php` -
![Screenshot (92)](https://user-images.githubusercontent.com/108669344/183403374-9d1bee71-3591-4659-b86f-a35354e2006b.png)
* Allow user to import data from exported csv. Data is processed and stored in the database. The user must be logged in to do so. 


### `stats.php` -
![Screenshot (93)](https://user-images.githubusercontent.com/108669344/183403880-cc886677-eb45-4576-8396-27467f2e6c96.png)
* Show stats of a user such as bifurcation of activities, number of activities, weekly and yearly logged items etc.

### `admin.php` -
* All the adminstrative functions such as member count, member deletion and member data/authorization will be displayed here.
![Screenshot (94)](https://user-images.githubusercontent.com/108669344/183587338-7e556384-2292-47ad-9bd6-820970af89d2.png)
* This Section of the page shows the website's total stats.
![Screenshot (95)](https://user-images.githubusercontent.com/108669344/183587383-eb3475d2-ade8-4a14-bae5-7a2822058185.png)
* This section of the page shows all the users registered on the website and allows the admin to view and also delete the user.
![Screenshot (96)](https://user-images.githubusercontent.com/108669344/183587415-680ce82e-a109-47c3-b214-e9b771b1895b.png)
* This page is displayed whenever an Unauthorized user tries to access the admin page.


### `about.php` -

### `404 Error.php` -
![Screenshot (97)](https://user-images.githubusercontent.com/108669344/183587469-cf81cfff-4af1-4c27-98ba-5bb6d4550ffe.png)
* This page is displayed whenever there is any error or bug while displaying or accessing any page or content on the website.

### `RecommendationML/index.php` -
