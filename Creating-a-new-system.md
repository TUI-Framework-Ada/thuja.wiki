## Basic structure

All systems are intended to be able to run when given only a list of entities. With Thuja, this is done by creating a procedure with a signature like the following:

```ada
procedure MySystem (Entity_List_PO : in out ECS.Entity_Components_PO);
```

To actually get into the internals of the system, we start by obtaining thread-safe access to the entity list. This is required because systems have to find the entities they wish to operate on, and if a new entity is added to the entity list while a system is iterating through it, that system could miss the entity, or even have its iteration become corrupted (this has been called "tampering with [the] cursor", in the context of Ada containers).

```ada
procedure MySystem (Entity_List_PO : in out ECS.Entity_Components_PO) is
   Entity_List : ECS.Entity_Components_Ptr;
begin
   --  Wait for inclusive lock for entity list
   Entity_List_PO.Claim_Reading (Entity_List);

   --  TODO do stuff...

   --  Release lock on entity list
   Entity_List_PO.Release_Reading;
end MySystem;
```

We now have a pointer to the entity list, from which we can start searching through the entities. We run `Claim_Reading` to get access to the entity list while telling the protected object wrapping it that we won't be adding or removing any entities.

If we did want to add or remove entities, we'd have to release our locks on the entity list (and to be safest, exit any loops on the entity list we may be in), then run `Add_Entity` or `Remove_Entity` respectively. These subprograms run `Claim_Writing`, which blocks until all locks in use have been released. Neither of the claim subprograms will automatically release locks claimed earlier in the thread, so we have to release any locks we had claimed before those calls to avoid deadlocks. If we want to keep accessing entities after that, we'll have to re-claim the locks we released, so the library doesn't think it can still edit the list while we're using it.

For more information on the protected objects added by Thuja for access/edit management, please see the page on [using thread-safety constructs](https://github.com/TUI-Framework-Ada/thuja/wiki/Using-thread%E2%80%90safety-constructs).

## Finding entities

With a pointer to the entity list, we can now start using it to find the entities we want to look at. Thuja adds several subprograms to help with this, but the one you'll probably use most is `Get_Entities_Matching`. This takes the entity list and a vector of component tags as arguments, and returns a vector of entity IDs containing the IDs of all entities which have all of the components listed. This vector can be iterated over, and we can use the matched entity IDs with `Get_Entity_Components` to get pointers to the component lists for each entity.

```ada
--  ...
   Search_Component_Tags : constant IDs.Component_Tag_Vector.Vector :=
     Components.Widget_Component_T'Tag &
     My_Component_T'Tag;
   Single_Search_Tag : constant Component_Tag_Vector.Vector :=
     Component_Tag_Vector.To_Vector (My_Component_T'Tag, 1);

   Matched_Entities : IDs.Entity_ID_Vector.Vector;
   Component_List : ECS.Components_Ptr;
begin
   --  Search for entities matching the list of components
   Matched_Entities := ECS.Get_Entities_Matching (Entity_List.all, Search_Component_Tags);

   for EID of Matched_Entities loop
      --  Get pointer to the component list for the current entity
      Component_List := ECS.Get_Entity_Components (Entity_List.all, EID);
      --  TODO do stuff...
   end loop;
--  ...
```

## Reading & editing components

The only recommended way to gain access to a component is through `Get_Component_Ptr`. This subprogram returns a reference that we can use to directly read and edit component field values, without needing to write an updated copy of a component after reading and performing edits. In addition to this, `Get_Component_Ptr` also automatically sets up object protection on the entity which will release its own lock after the component leaves scope, so that we don't need to explicitly claim an entity before using its components.

The following block may be used to easily set up access to any field of any component, built into the library or not.

```ada
--  ...
      declare
         --  Obtain a view to the component, to allow thread-safe direct modification
         My_Component : My_Component_T renames
           My_Component_T
             (ECS.Get_Component_Ptr
                (Component_List, My_Component_T'Tag)
                .Data.all);
      begin
         --  TODO do stuff...
         --  Ada.Text_IO.Put_Line (My_Component.Field_1'Image);
         --  My_Component.Field_2 := 10;
      end;
--  ...
```

## Adding/removing components

To add or remove a component to/from an entity, you'll first need to make sure you don't already have that entity claimed. To do so, you'll have to leave the scope of any blocks that have access to a component pointer obtained through `Get_Component_Ptr`--this is because leaving the scope of component pointers causes them to automatically release their entity locks as they deallocate. Once you don't have any entity locks remaining, you'll want to access the `PO` field of your entity's components list, and run its `Claim_List` subprogram. Then you can run either `Add_Component` or `Remove_Component` to perform their respective functions, with `Add_Component` taking the entire record to be added and `Remove_Component` taking either the ID of the component or the tag of its type.

```ada
--  ...
         --  Ada.Text_IO.Put_Line (My_Component.Field_1'Image);
         --  My_Component.Field_2 := 10;
      end;

      Component_List.PO.Claim_List;

      declare
         Text_C : constant Components.Text_Component_T := (
           Text       => Ada.Strings.Unbounded.To_Unbounded_String ("Hello, world!"),
           Text_Color => Graphics.Red,
           others     => <>
         );
      begin
         ECS.Add_Component (Component_List.all, IDs.To_CID ("text"), Text_C);
         ECS.Remove_Component (Component_List.all, My_Component'Tag);
      end;

      Component_List.PO.Release_List;
--  ...
```

## Example system

```ada
----------
--  Marquee Text System
--  Rapidly scrolls text components left or right
----------
procedure MarqueeTextSystem (Entity_List_PO : in out ECS.Entity_Components_PO) is
   Entity_List : ECS.Entity_Components_Ptr;
   Search_Component_Tags : constant IDs.Component_Tag_Vector.Vector :=
     Components.Text_Component_T'Tag &
     Marquee_Component_T'Tag;
   Matched_Entities : IDs.Entity_ID_Vector.Vector;
   Component_List : ECS.Components_Ptr;
begin

   --  Wait for inclusive lock for entity list
   Entity_List_PO.Claim_Reading (Entity_List);
   --  Search for entities matching the list of components
   Matched_Entities := ECS.Get_Entities_Matching (Entity_List.all, Search_Component_Tags);

   for EID of Matched_Entities loop
      Component_List := ECS.Get_Entity_Components (Entity_List.all, EID);
      declare
         --  Obtain a view to the components, to allow thread-safe direct modification
         Text_C : Components.Text_Component_T renames
           Components.Text_Component_T
             (ECS.Get_Component_Ptr
                (Component_List, Components.Text_Component_T'Tag)
                .Data.all);
         Marquee_C : Marquee_Component_T renames
           Marquee_Component_T
             (ECS.Get_Component_Ptr
                (Component_List, Marquee_Component_T'Tag)
                .Data.all);
         Text_Length : Positive;
      begin

         --  Read/update component as needed by interacting with it through the view
         --  Here, we create an effect like a text marquee

         --  Bounds check
         Text_Length := Ada.Strings.Unbounded.Length (Text_C.Text);
         if Text_Length > Positive'First then
            if Marquee_C.Direction = Left then
               --  Slide to the left
               Text_C.Text := Text_C.Text (Positive'First+1 .. Text_Length)
                 & Text_C.Text (Positive'First);
            elsif Marquee_C.Direction = Right then
               --  Slide to the right
               Text_C.Text := Text_C.Text (Text_Length)
                 & Text_C.Text (Positive'First .. Text_Length-1);
            end if;
         end if;

      end;
   end loop;

   --  Release lock on entity list
   Entity_List_PO.Release_Reading;
end MarqueeTextSystem;
```