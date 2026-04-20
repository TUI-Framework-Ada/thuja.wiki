Thuja uses a few protected object types for implementing a system of claiming and releasing "locks" on objects. These types each include 2 sets of claiming and releasing subprograms. Despite the varying names of the subprograms, they all cover the same concepts: one is used for accessing a list element and allows multiple threads to hold a lock at once ("element"), and the other is used for adding or removing elements from the list (or "tampering with cursors") and only one may be held at a time ("list"). Since an element and list lock cannot be held at the same time, it is recommended to only claim list locks when necessary, and to release them as soon as possible.

## Entity list locks

```ada
protected type Entity_Components_PO is
   --  Element, multiple allowed
   entry Claim_Reading (Entity_List : in out Entity_Components_Ptr);
   procedure Release_Reading;
   --  List, one allowed
   entry Claim_Writing (Entity_List : in out Entity_Components_Ptr);
   procedure Release_Writing;
end Entity_Components_PO;
```

Entity lists specifically require running `Claim_Reading` or `Claim_Writing` to gain access to them, and return a pointer to their contents through their corresponding in-out parameters. Entity list locks are not automatic, and require running `Release_Reading` or `Release_Writing` once they are no longer needed.

Entity list locks are not blocked by entity locks; a pointer to an entity's component list will not be affected by addition or deletion of another entity to the entity list it is stored in.

## Entity locks

```ada
protected type Components_PO is
   --  Element, multiple allowed
   entry Claim_Element;
   procedure Release_Element;
   --  List, one allowed
   entry Claim_List;
   procedure Release_List;
end Components_PO;
```

Element locks for entities are automatically claimed when running `Get_Component_Ptr`, and are automatically released when the pointer returned by that function is deallocated (which generally happens when execution leaves the pointer's scope). Access to components is not gated behind the protected object, although bypassing it is unsafe in multithreaded environments and is not recommended.

List locks for entities require explicitly running `Claim_List` to gain access and `Release_List` to relinquish it.

Entity locks are not blocked by entity list locks; a component may be added to an entity while another thread has either lock on the entity list it is stored in.

## Subprograms that use locks

### Which claim new locks

| Name | Object | Claim type | Note |
| ---- | ------ | ---- | ---- |
| Add_Entity | Entity list | List | |
| Get_Active_Tab | Entity | Element | |
| Get_Active_Tab | Entity list | Element | |
| Get_Component_Ptr | Entity | Element | Claim remains after call |
| Get_Entities_Matching | Entity | Element | |
| Initialize_World | Entity | List | |
| Initialize_World | Entity list | List | Via Add_Entity call |
| Make_Widget | Entity | List | |
| Make_Widget | Entity list | List | Via Add_Entity call |
| Make_Widget_With_BG | Entity | List | |
| Make_Widget_With_BG | Entity list | List | Via Make_Widget call |
| Mark_All_Flex_Dirty | Entity | Element | |
| Move_Widget | Entity | Element | |
| Move_Widget | Entity | List | |
| Move_Widget_By | Entity | Element | |
| Move_Widget_By | Entity | List | Via Move_Widget call |
| Remove_Entity | Entity list | List | |
| SelectionSystem | Entity list | Element | |
| TabInitSystem | Entity | Element | |
| TabInitSystem | Entity list | List | |
| TabSwitchSystem | Entity | Element | |
| TabSwitchSystem | Entity list | List | |

### Which need existing locks

| Name | Object | Claim type | Note |
| ---- | ------ | ---- | ---- |
| Add_Component | Entity | List | |
| Get_Component | Entity | *Either* | |
| Get_Component_ID | Entity | *Either* | |
| Get_Component_IDs | Entity | *Either* | |
| Get_Entity_Components | Entity list | *Either* | |
| Get_Entities_Matching | Entity list | *Either* | |
| Has_Component | Entity | *Either* | |
| Move_Widget | Entity list | *Either* | |
| Move_Widget_By | Entity list | *Either* | |
| Mark_All_Flex_Dirty | Entity list | *Either* | |
| Remove_Component | Entity | List | |