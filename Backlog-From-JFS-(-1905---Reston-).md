#### User Microservice
* Trainee Rest Controller tests need to test RestAPI.

#### Browser Support
* Specifically within the category settings, when going to edit a category the fields don't automatically populate when a category is selected when using Chrome. This feature seems to work as intended when using Firefox/Edge. Haven't tested other browsers.

### Category Service ###
* Research the rxjs library and implementing observables and sequences into the service class or component properly. probably just adding some micro-text that says click do deactivate. 

#### Login feature
* The assessment category has an owner field that will take the logged-in user and set that as the owner. There is no login feature yet so this is just populated with the value 1 at the moment.
### Front-End  ###
* Consistency in error handling between the different trainer features.  When editing a trainer, an error message should display, but not close the modal.  This feature is present in the add trainer feature, and should be reflected in the edit trainer feature. 
* Add front-end validation to ensure that all fields are filled properly in the modal before clicking Submit, preventing an unnecessary call to the database.