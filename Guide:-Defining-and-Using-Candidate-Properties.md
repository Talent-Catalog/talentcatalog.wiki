Candidates have a number of tables dedicated to them in the Postgres database. The candidate table is the main one, but it links to other related tables through the candidate id or user_id field. For example, tables such as users, candidate_attachment, candidate_certification etc. All of these tables have fields (columns) with fixed names and types relating in some way to a candidate.

In addition to those standard database fields candidates can also have properties which are "name-values". These are stored in the candidate_property table. The advantage of properties is that a new property can easily be added without adding a new field to a table in the database. The disadvantage is that they are not so easy to search on and also that all values are stored as a single text type.

You can add a new property name and value to any candidate just by adding a new record to the candidate_property table. The only restriction is that a given candidate can only have one property with a given name. In other words [candidate_id, name] must be unique.

# Defined Properties
There is also a (new) table called candidate_property_definition. This table provides additional information about a candidate property with a particular name. It allows better control of property naming. For backward compatibility, not every property with a given name in the candidate_property table has to have a definition for that name in the candidate-property_definition table. However, it is desirable.

All Candidate Forms (see [[Guide: Creating a new Candidate Form Task]]) should use defined properties rather than undefined properties (along with candidate fields) when capturing data into a Candidate Form entity.

Defined properties are automatically loaded by the front end (Angular) code and can be selected by users when publishing lists of candidates. This allows candidate property data to be published into Google sheets.