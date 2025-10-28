
## Server 
1. Use Flyway to create an entry in the candidate_form table with the name a description of the new form. For example called "MyFirstForm"
1. Use Flyway to create an entry in the task table for a new FormTask called MyFirstFormTask associated with the above form.
1. Create a MyFirstForm class - MyFirstForm.java which extends CandidateFormInstanceHelper. This defines the data in the form and how it is stored.
1. Create a MyFirstFormData class - this is the DTO for the data
1. Create a MyFirstForm API. The API populates MyFirstForm from the incoming MyFirstFormData. It also provides a get method for retrieving the current contents of the form. 

## Angular
1. Create a MyFirstFormComponent which implements ICandidateFormComponent<MyFirstFormData>. 
1. Create a MyFirstFormData which encapsulates the data in the MyFirstForm entity. Effectively it is the DTO of the entity.
1. Add a getMyFirstForm and a createOrUpdateMyFirstForm call to CandidateFormService. They connect to the server MyFirstForm API
1. Add an entry to componentMap of CandidateFormService, mapping the name 'MyFirstForm' to MyFirstFormComponent

# More Detail

See the doc of candidate-form.ts in the Angular code.

# Use

Now you can assign MyFirstFormTask to any candidate. Once assigned, the candidate will see the task. When they click on it, the MyFirstFormComponent will be displayed. They can fill in the fields and click submit. That will complete the task and the data will be stored on the database.
