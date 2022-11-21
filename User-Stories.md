# Users
### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a home page.
      * So that I can easily log out to keep my information secure.

# Sets and cards
* As a non logged in user I see a random selection of sets on my home page
* As a logged in user I can see a list of my sets on my home page and a button to create a new set
* If I click on a set it takes me to the set page where I can click through my set cards using arrows
* Each card has a picture of a piece of art and clicking on it flips the card to show the name, artist, and date of the piece
* There is a section where I can add notes to each card 

# Comparison
* As a non logged in user I see a random selection of comparisons on my home page
* As a logged in user I can see a list of my comparisons on the home page and a button to create a new comparison
* If I click on a comparison it takes me to the comparison page which shows two works of art side by side
* Below each art work is the year artist and title of the piece 
* At the bottom there is a space for me to write notes and a comparison essay

# Search sets and comparisons
* There is a everpresent search bar on the nav bar
* I can search for sets and comparisons that match a keyword or phrase
* Results are shown on a search results page

# Search artwork

* As a user I want to be able to search artwork to add to my sets and comparisons
* A search bar will appear on my set or comparison page when I hit the add new art work button
* I can search the harvard gallery api for art to add to my set or comparison

# Annotation

* For each art work in a comparison and in each set card I can click on the image which allows me to annotate the image
*annotations can be toggled on and off changing whether they are visible
* my annotations persist between sessions