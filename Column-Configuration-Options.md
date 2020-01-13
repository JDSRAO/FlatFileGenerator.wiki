# Column Configuration Options
A typical column format will contain the below options
- Name : Column name
- Type : Column type
- Config : Column configuration

## Supported Column Types
- string
- date
- int
- float
- bool
- default
- email
- list

## String Type Column Configuration Options
- Length - Length of the random string to be generated, this is excluding the prefix and suffix. If not specified default value of 5 will be taken.
- Prefix - Prefix to be added to the generated string. This is optional.
- Suffix - Suffix to be added to the generated string. This is optional.
- LowerCase - Should the generated string be in lower case. This is optional and default value will be true.
