# Welcome to the themapper wiki!

themapper is minimalistic and fast ADO.NET entity mapping library.

## Usage example

**DBMapper** class is thread-safe singleton. It will recursively iterate through all assemblies of your entry assembly and initialize all needed data for mapping.

### Attributes

**DBEntity** attribute is used to identify, that your class is database entity.
**DBField** attribute is used on public properties, to identify that property is database field. It has two properties
    1. **FieldName** (string) - set it if property name does not match with DB field name.
    2. **Order** (Int16) - used for converting entities to rows in a DataTable with specified order.

```
        [DBEntity]
        public class User
        { 
            [DBField(Order = 0)]
            public int Id { get; set; }

            [DBField(Order = 1, FieldName = "Login")]
            public string UserName { get; set; }

            [DBField(Order = 2, FieldName = "PassHash")]
            public string Password { get; set; }
        }
```

### Code example

```
            using (SqlConnection conn = new SqlConnection("Your connection string here"))
            {
                using (SqlCommand cmd = conn.CreateCommand())
                {
                    cmd.CommandText = "SELECT TOP 10 * FROM [Users]";
                    conn.Open();
                    using (IDataReader rdr = cmd.ExecuteReader())
                    {
                        // read to end and return list of mapped entities
                        List<User> users = themapper.DBMapper.Instance.Map2List<User>(rdr);

                        // convert that list into DataTable, useful when passing
                        // user defined table types to stored procedures/functions
                        DataTable tbl = themapper.DBMapper.Instance.ToTable<User>(users);
                    }
                }
            }
```

