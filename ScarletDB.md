## _class_ ScarletDB
- `insert(doc: dict) -> None`

Inserts a new document into the database. 
### `insert_many(docs: List[dict]) -> None`

Inserts many documents into the database.
### `get(query: Union[dict, int], one: bool = False, return_indices=False, query_by_index=False) -> List[dict]`
#### Indices is spelled wrong in the current version, it will be fixed next release.
- - `query` - When not querying by index (default), send a dict where all keys and values must be contained within the document to have it returned. [Example](https://github.com/Xd-pro/ScarletDB/wiki/Examples#query).
- - `one` - If true, documents only need to match one of the key value pairs in `query`.
- - `return_indices` - If true, get will return an index of `list` rather than a document.

### `remove(query: Union[dict, int], query_by_index=False, one=False) -> None`
Removes a document from the database. Queried the same as `get`.

### `update(query: Union[dict, int], value: dict, query_by_index=False) -> None`
Updates some entries in the database. Queried the same as get.
- - `value` - The keys and their values in this dict will be put into the document.

### `replit(self, name: str) -> None`
Sets the database up for use on [replit](https://replit.com). Call this after initializing the class.
- - `name` - The replit DB key to store scarlet under. This should be unique per instance.