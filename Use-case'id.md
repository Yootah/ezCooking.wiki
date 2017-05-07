Siin on meie seitse kasutusjuhtu, mis katavad kõik [kasutajalood](https://github.com/Yootah/ezCooking/wiki/Etapp-5#muudatused-kavas):  
  
**USE CASE #1**  
Login and view post by me and others and log out  
Primary actor: Member (Registered user)  
Success Guarantees: User can login and view their own profile page, alongside with their own posts, and can view others' posts from News page. And then manages to log out  
Preconditions: Webpage ezcooking.cs.ut.ee is opened, no user is logged in  
Basic flow: 
1. User opens the "Log in" tab.
2. User writes the username "Testforme" and pasword "testforme" (case-sensitive, without quotes)
3. User clicks "Log in"
4. User then is redirected to their Profile page
5. User's recipe count is 1.
6. The page contains info about a post named "Tested 2017-05-08 02:12:34"
5. User then proceeds to click on "News" tab
6. User sees at least one recipe on the Welcome page
7. User then logs out and is then returned to welcome page with Log in tab.
Extensions: 
2.a Assuming the user is logged on to Facebook, they click the Facebook icon button and are redirected to their profile where they see their full name after "Hello, "
2.b Log in fails and User is prompted info that it has failed.  
  
**USE CASE #2**  
Registering to the site and being able to see Profile page and New post page  
Primary actor: Member  
Success Guarantees: Member succeeds creating a registered user and can visit their profile page and open "New Post" page.  
Preconditions: webpage ezcooking.cs.ut.ee opened, no user logged in  
Basic Flow: 
1. User opens "Register" tab
2. User enters their credentials (Testforme2, testforme2) and clicks "Register"
3. User is redirected to their Profile page.
4. User can now see and click on the New post button on the right of the screen
5. User can now see and click on the Profile tab in the navigation bar
Extensions: 
3.a user fails to register and is asked to do it again
3.a.1 after failing the user can't see the New post button and Profile tab
  
**USE CASE #3**  
Post a recipe for the user and others to see  
Primary actor: Member  
Success Guarantees: User can log in and post their own recipe  
Preconditions: Webpage ezcooking.cs.ut.ee opened and user Testforme is logged in  
Basic Flow: 
1. User clicks on the "New Post" button
2. User names the recipe "Test" (without quotes)
3. User enters estimated time: 00:00:01
4. User enters the following specifications of one ingredient: 
	amount: 1
	unit: pcs
	manufacturer: any
	name: something
5. User enters a step:
	Do something
6. User enters the picture url of the recipe:
	http://www.learningspy.co.uk/wp-content/uploads/2016/05/Testing_in_Progress.gif
7. User enters a short description:
	Posted for automated testing
9. User clicks on "Post me!" button
10. User is redirected to the newly created post page and sees the exact same recipe name 
as they entered.
11. User clicks on News.
12. User can see their post as the front post on the page.
Extensions:
4.a.1 User can add one more ingredient by clicking "Click to add ingredients"
4.a.2 The data entered will be:
	amount: 100
	unit: g
	manufacturer: any
	name: something else
5.a.1 User can add an additional step to creating the food by clicking "Click to add steps"
5.a.2 The data entered will be: Do something else
10.a The user sees the second step and ingredient as well
  
**USE CASE #4**  
User can see other recipes in the News tab and can choose a random recipe with the Random Post button  
Pimary actor: Member  
Success Guarantees: User can see recipes ordered by date and see random posts  
Preconditions: Webpage ezcooking.cs.ut.ee is open, test case 3 is complete (a post added), user Testforme is logged in  
Basic Flow: 
1. User can see a post on the Welcome page
2. User clicks on the "Random post" button 
3. User is redirected to a post page of a recipe which is likely not the one they just created
Extensions: 3.a User continues clicking on the Random Post button and sees at least one different recipe after 5 clicks  
  
**USE CASE #5**  
Change language  
Primary actor: Member  
Success Guarantees: Language can be changed between Estonian and English  
Preconditions: Webpage ezcooking.cs.ut.ee is open  
Basic Flow: 
1. The user sees "Latest news" written in english and the navigation bar containing only words in English
2. User clicks on the Estonian language button (in the navbar, the shape of Estonian flag)
3. The user sees "Viimased uudised" in place of "Latest news" and the navigation bar containing only words in Estonian
Extensions:
3.a User now clicks the English language button
4.a The user sees "Latest news" written in english and the navigation bar containing only words in English
  
**USE CASE #6**  
Search for recipes  
Primary actor: Member  
Success Guarantees: User can find the recipe "Peeled banana" and navigate to its page  
Preconditions: Webpage ezcooking.cs.ut.ee/search is open  
Basic Flow: 
1. User sees a page with a search bar
2. User enters a search word "pe"
3. The user clicks the button with a magnifying glass at the end of the search bar
4. The search results are displayed in a table (without refreshing the page)
5. The results table contains at least the following recipes: Peeled banana, Pizza Pepe-roni, Magnificent recipe
6. The user clicks on "Peeled banana" title and is redirected to the recipe's post page
Extensions: 
2.a user enters a search word "none"
3.a No recipes are found
4.a Instead of the table the user sees a text "No posts found, sry wrong litterbox"
  
**USE CASE #7**  
See the map and info about the dev team  
Primary actor: random user  
Success Guarantees: The user can see a greeting, a disclaimer.  
Preconditions: Webpage ezcooking.cs.ut.ee/aboutus is opened  
Basic flow: 
1. User confirms that the heading is "Cheers from ezCooking team"
2. User confirms that there is a disclaimer "Disclaimer: Some of us have no idea what's going on"
