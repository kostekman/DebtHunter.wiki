##General purposes of the program:

Group of ppl wants to synchronize their spendings on one thing,

User want to keep track of his debtors.

##Use cases:

Add debt

Remove debt

Add debtor

Add group

Check group spendings

Add needed product

Send a payment reminder -> preferably via FB

##Interesting functionalities:

Face recoginition -> make a photo, write amount on it, automatically detect and add debt if debtor known, if not ask to add him to list.

Gesture recognition -> open group/debtor automatically if saved gesture is made.

Fast event -> quick version of group, description + amount + photo(face recoginiton -> can be connected to fb, matching debtors with ppl in photo)

Connection with PayU to automatically pay the debt.


##Modules:
#Package -> description
* Beans -> classes connected with logic, very simple(Person, DebtEntry, Group, ItemNeeded)
* Core -> logic of application, fullfilling use cases
* db -> db configuration if needed(may use hibernate)
* GUI -> simple gui for testing 
* clientmanager -> dealing with clients, to think through
	
##Would need:
	FB integration
	FaceAnalysys module integration
	Android gui, web gui
	
##Cycle of implementation:

1. Beans with hibernate integration
2. Logic for proper bean manipulating
3. Swing GUI(basic functionality)
4. Web API
5. Web UI with full functionality coverage
6. Android UI with full functionality coverage

Each cycle should be 100% unit test covered. (TDD preferably)

##Technologies to be used:
	* Hibernate
	* Spring
	* AndroidSDK
	* PostgreSQL(or other free db engine)
	* JavaScript	
	* HTML(5?)
	* CSS
        * RestAPI
	* Maven
	* GitHub
	
	Create documentation for API.
	

