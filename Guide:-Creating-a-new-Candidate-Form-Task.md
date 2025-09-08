# Server 
1. Create a Candidate Form entity, for example called MyFirstForm - Flyway
1. Create a FormTask called MyFirstFormTask associated with the above form - Flyway
1. Create a MyFirstForm entity - MyFirstForm.java which extends CandidateFormInstance and is associated with table candidate_form_instance. This defines the data in the form and how it is stored.
1. Create a MyFirstFormData - this is the DTO for the data
1. Create a MyFirstForm API, service and repository

# Angular
1. Create a MyFirstFormComponent which implements ICandidateFormComponent<MyFirstFormData>. 
1. Create a MyFirstFormData which encapsulates the data in the MyFirstForm entity. Effectively it is the DTO of the entity.
1. Add a getMyFirstForm and a createOrUpdateMyFirstForm call to CandidateFormService. They connect to the server MyFirstForm API
1. Add an entry to componentMap of CandidateFormService, mapping the name 'MyFirstForm' to MyFirstFormComponent

# More Detail

See the doc of candidate-form.ts in the Angular code.

# Use

Now you can assign MyFirstFormTask to any candidate. Once assigned, the candidate will see the task. When they click on it, the MyFirstFormComponent will be displayed. They can fill in the fields and click submit. That will complete the task and the data will be stored on the database.

# Future

Using Spring Data Rest it should be possible to avoid the need for creating the MyFirstForm API and service on the server in step 4 above.

??? Repository should return MyFirstFormData 