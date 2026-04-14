Thuja uses a few protected object types for implementing a system of claiming and releasing "locks" on objects. These types each include 2 sets of claiming and releasing subprograms. Despite the varying names of the subprograms, they all cover the same concepts: one is used for accessing a list element and allows multiple threads to hold a lock at once, and the other is used for adding or removing elements from the list (or "tampering with cursors") and only one may be held at a time.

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