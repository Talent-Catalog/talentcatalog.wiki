Candidates have a number of tables dedicated to them in the Postgres database. The candidate table is the main one, but it links to other related tables through the candidate id or user_id field. For example, tables such as users, candidate_attachment, candidate_certification etc. All of these tables have fields (columns) with fixed names and types relating in some way to a candidate.

In addition to those standard database fields candidates can also have properties which are "name-values". These are stored in the candidate_property table. The advantage of properties is that a new property can easily be added without adding a new field to a table in the database. The disadvantage is that they are not so easy to search on and also that all values are stored as a single text type.

You can add a new property name and value to any candidate just by adding a new record to the candidate_property table. The only restriction is that a given candidate can only have one property with a given name. In other words [candidate_id, name] must be unique.

# Defined Properties
There is also a (new) table called candidate_property_definition. This table provides additional information about a candidate property with a particular name. It allows better control of property naming. For backward compatibility, not every property with a given name in the candidate_property table has to have a definition for that name in the candidate-property_definition table. However, it is desirable.

All Candidate Forms (see [[Guide: Creating a new Candidate Form Task]]) should use defined properties rather than undefined properties (along with candidate fields) when capturing data into a Candidate Form entity.

Defined properties are automatically loaded by the front end (Angular) code and can be selected by users when publishing lists of candidates. This allows candidate property data to be published into Google sheets.

# Creating a New Defined Property
You just need to add a new row to the candidate_property_definition table. At the moment, using Flyway is probably the best way to do that.

- name is required and must be unique.
- label is used as the column header for property values in the Google Sheet published from a Talent Catalog list of candidates. It is optional. If label is not defined, the name is used as the label.
- definition is optional and currently not used. But it is text describing the meaning and use of the property. It can be useful to have in the database even if it is not currently displayed externally. Properties should be well defined.
- type is optional and currently not used. All property values are stored as text. However, they may be captured as numbers or dates or enums or long text (the Candidate Form entity and the corresponding Angular Candidate Form component can constrain the value to a given type). Knowing the type in the property definition can help with sorting and display of values.
