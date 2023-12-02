A panel for tools that don't fit the others' categories (although that classification might be changed in the future, depending on new features or observed usage).

---

- [Item Names Prefixer.](#item-names-prefixer)
  - [Requirements.](#requirements)

---

# Item Names Prefixer.

![Alt text](images/zg_swtor_misc_tools_prefixer_010.png)

## Requirements.

* A selection of items (including Collections), be it in the 3D View or the Outliner.
  
It allows for adding a prefix to any item selected in the 3D View or in the Outliner(where **we can select and prefix Collections, too**). What's more, **it's smart enough to prefix any selected object's materials without needing to explicitly select them, too, plus any skeleton's internal data-block**.

The motivation behind those specific features is to apply them to SWTOR character imports done by the Character Assembler tool. That lets us make all their names unique enough to be able to do several imports in a same Blender project (for example, different sets of armor) without making an utter mess of their objects and, especially, of their materials.

(If our renaming needs are more complex than that, then it's Blender's own Batch Renaming tool's turn)