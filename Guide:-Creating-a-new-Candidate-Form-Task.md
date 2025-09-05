# Server 
* Create a Candidate Form entity, for example called MyFirstForm - Flyway
* Create a FormTask called MyFirstFormTask associated with the above form - Flyway
* Create a MyFirstForm entity - MyFirstForm.java which extends CandidateFormInstance and is associated with table candidate_form_instance.
* Create a MyFirstForm repository, service and API

# Angular
* Create a MyFirstFormComponent which implements ICandidateFormComponent<MyFirstFormData>. MyFirstFormData encapsulates the data in the MyFirstForm entity. Effectively it is the DTO of the entity.
* Add an entry to componentMap of CandidateFormService, mapping the name 'MyFirstForm' to MyFirstFormComponent

# Use

Now you can assign MyFirstFormTask to any candidate. Once assigned, the candidate will see the task. When they click on it, the MyFirstFormComponent will be displayed. They can fill in the fields and click submit. That will complete the task and the data will be stored on the database.