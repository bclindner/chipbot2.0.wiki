## Usage

Karma can be manipulated with the following commands:
* `subject++`: Upvotes `subject`, removing 1 karma.
* `subject--`: Downvotes `subject`, removing 1 karma.
* `subject~~`: Checks the karma of `subject`.

## Database Structure

Data is stored in the DB file under the `karma` key. Structure should be about as follows:
```json
{
  "karma": {
    "subjects": {
      "subject": 10,
      "anothersubject": -100,
      "otherm": -10000
    }
  }
}
```