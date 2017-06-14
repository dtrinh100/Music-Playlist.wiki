# Embedding vs. Referencing MongoDB Documents

This document discusses the pros and cons of `embedding` and of `referencing` MongoDB BSON-documents.

## TLDR
#### General Rules
- If you have a large quantity of sub-BSON-documents or if they are large, `referencing` a separate collection is ideal.
- If you have a small quantity of sub-BSON-documents and/or if they are small, `embedding` should be preferred.


***


## Embedding
#### Pros
- Tends to be faster since all you need is a single query-call.
  - **Special Note**: you can omit the sub-BSON-documents when you query.

#### Cons
- A document, including all of its `embedded` documents and arrays, can **not** exceed 16MB.

#### Example
```python
db.users.find();

# {_id: 1, username: 'example_username', ..., playlist: [
#  {title: 'song_title_one', ...'},  
#  {title: 'song_title_two', ...'},
# ]}
```

## Referencing
#### Pros
- Greater querying flexibility

#### Cons
- Requires additional query-call(s) to the DB to retrieve the referenced document.

#### Example
```python
db.users.find();

# {_id: 1, username: 'example_username', ...}

db.playlist.find();

# {_id: 1, username_id: 1, title: 'song_title_one', ...}
# {_id: 2, username_id: 1, title: 'song_title_two', ...}
```