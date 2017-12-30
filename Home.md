## Welcome to the Wiki of Mumuki SQLite Runner!

### Types of Tests

In SQLite Runner, tests should be written in [YAML](https://es.wikipedia.org/wiki/YAML) format.

Test type should be: `datasets`, `query`, `final_dataset` or `display`.

#### Datasets

This type need explicit expected results.

```yaml
type: datasets
seed: |
  INSERT INTO table VALUES ('dato 1');
  INSERT INTO table VALUES ('dato 2');
expected: |
  id|descrip
  1|dato 1
  2|dato 2
```

* `seed`: _(optional)_ If you need to insert extra data before check student's solution
* `expected`: **(required)** You have to set explicit expected solution. When student's query is executed, returned data will be compared with your _expected_ data. It's important to set table headers. This expected dataset is on **SQLite output format with `.headers on`**


#### Query

This type need a query as solution.

```yaml
type: query
seed: |
  INSERT INTO table VALUES ('dato 1');
  INSERT INTO table VALUES ('dato 2');
expected: SELECT * FROM table;
```

* `seed`: _(optional)_ If you need to insert extra data before check student's solution
* `expected`: **(required)** You have to set a query as solution. That query will return a dataset wich will be compared with dataset resulting from executing student query. **The comparision is over results not query string**. That means that, for example, in a `table<id, name>`, queries `SELECT * FROM table;` and `SELECT id, name FROM table;` are equivalent.
