## Data Structure
Grapes uses a simple data storing structure, which goes as follows:

> `file_loc`/`data_directory` -- **Base data directory**
> >
> > `file_loc`/`data_directory`/tables -- **Tables directory**
> > >
> > > `file_loc`/`data_directory`/tables/definition.bin -- **Definition file (consistent data)**
> > >
> > > `file_loc`/`data_directory`/tables/{table}.grape -- **Table file**

## Class Methods

Method | What is this? | Arguments | Returns
---|---|---|---
\_\_init\_\_ | Class initializer | *str* `file_loc` (directory where data is stored, pass \_\_file\_\_), *str* `data_directory` defaults to: `/data` | 
\_\_generate\_files | Generates files based on the `dir_structure` passed | *dict* `dir_structure` | 
\_\_update_definition | Reads the contents of the `definition.bin` file and updates internal `self.__tables` |  | 
\_\_upgrade_definition | Writes the internal `self.__tables` into the `definition.bin` file |  | 
force\_reload | Calls `__generate_files` and `__update_definition` |  | 
create\_table | Creates a new table in the database | *grapes.Table* `table` | 
delete\_table | Deletes a table in the database (will error if it does not exist) | *str* `table_name` |
has\_table | Returns True or False depending on if the table name provided exists in the database | *str* `table_name` | *bool* `exists?`
insert\_into | Insert values into a table | *str* `table_name`, *tuple[any,...]* `values` | 
get\_all | Gets all data from a table | *str* `table_name` | *list[Union[tuple[any,...],None]]* `values`
get\_where | Gets the first occurrence of something in a table | *str* `table_name`, *str* `column_name`, *any* is_equal_to | *Union[tuple[any,...],None]* `occurrence`
get\_all\_where | Gets all occurrences of something in a table | *str* `table_name`, *str* `column_name`, *any* is_equal_to | *list[Union[tuple[any,...],None]]* `occurrences`