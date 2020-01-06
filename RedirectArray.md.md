# RedirectArray (content's type)

   * weak ref to _content_ (`std::weak_ptr<Content>`)

Cross-reference to an array elsewhere in the structure, possibly a parent of this one (cyclic reference).

## Details

Behaves exactly like _content_ (in length and indexing). May be used with [IndexedArray](IndexedArray.md) to cross-reference objects or build trees.