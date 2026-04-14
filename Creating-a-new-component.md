Due to how Thuja handles components, editing the library or specially registering each type is thankfully unnecessary. Any type that is a subtype of `Component_T` will be able to be added to an entity, have fields created for it, be accessed in runtime, etc.

### Component with fields

```ada
type My_Component_T is new Components.Component_T with record
   Field_1 : String;
   Field_2 : Integer := 0;
end record;
```

### Component with no fields (e.g. a marker)

```ada
type My_Component_T is new Components.Component_T with record
   null;
end record;
```