# abap-message-component

The small parts inside [abap-messages](https://github.com/whothefluff/abap-messages)
and [abap-exceptions](https://github.com/whothefluff/abap-exceptions).

## Why

Every ABAP system has that one `case` on the message type, usually in 40 copies with 40 opinions about `A` and `X`.
The code for the variables of a message is no better, because every kind of message hides them in another place.

Here, both problems have one answer each:

- **One reader for every message.**
  `zcl_msg_vars_reader` takes T100 messages, dynamic ones, RAP messages and exceptions, and returns a plain `symsg`.
- **One mapping between types and severities.**
  `zcl_msg_type_severity_pairs` knows that `A` and `X` don't exist in RAP and turns them into errors.
- **Defaults instead of dumps.**
  A message without a type gets the one of your choice.

You'll rarely need this repo directly, but the other two don't activate without it.

## Examples

### The variables of any message

```abap
final(types) = new zcl_msg_type_severity_pairs( i_severity_of_default = if_abap_behv_message=>severity-error
                                                i_type_of_default = 'E' ).

final(vars) = new zcl_msg_vars_reader( types )->read_basic( exception ).
```

### From the old world to RAP and back

```abap
final(severity) = types->severity_of( 'A' ). "error

final(old_type) = types->type_of( if_abap_behv_message=>severity-warning ). "W

final(survivor) = types->clean_type( 'X' ). "E
```

### An XCO message out of thin air

```abap
final(xco_message) = new zcl_xco_msg_fty( )->for( vars ).
```

## Dependencies

None.

Works in ABAP Cloud, also on steampunk (SAP BTP ABAP environment).
All public classes have a C1 release, so ABAP Cloud code in other software components can use them.
