# Server 
* Create a Candidate Form entity, for example called MyFirstForm
* Create a FormTask associated with the above form
* Create a MyFirstForm entity - MyFirstForm.java which extends CandidateFormInstance and is associated with table candidate_form_instance.
* Create a MyFirstForm repository, service and API

# Angular
* Create a MyFirstFormComponent which implements ICandidateFormComponent<MyFirstFormData>. MyFirstFormData encapsulates the data in the MyFirstForm entity. Effectively it is the DTO of the entity.
* Add an entry to componentMap of CandidateFormService, mapping the name 'MyFirstForm' to MyFirstFormComponent
