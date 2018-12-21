The heart of the BaltCoGo application runs of a `.json` data file. The following guide covers how to maintain this file.

## Environment

There are two different environments for BaltCoGo, `dev` and `prod`. The `dev` file contains Ids that correspond to Citysourced Staging environment and the Accela Dev environment. The production files point to both Citysourced prod and Accela Production.

Need to add something here about the different ids and environment.

**Links**
- [dev]()
- [prod]()

## Process
When updating the files you should follow this exact process to ensure we always have a working file, regardless of the environment.

1. Grab a copy of the `dev` file
1. Change the file to match your needs with **DEV** ids
1. Upload the file to dev and test
1. Once you are happy, [submit a pull request](#submitting-pull-request) through github to save your changes
1. Grab a copy of the `prod` file
1. Change the file to match your needs with **PROD** ids
1. Once you are happy, submit a pull request through github to save your changes
1. [Compare](http://www.mergely.com/editor) the dev and prod files. Everything should match apart from the ids
1. Upload your files to Production
1. Test and 🍾 

## Submitting Pull Request

Both development (into integration branch) and production (into the master branch) files should be their own pull requests. You should follow a general git workflow for feature branching in order to update either branch or if you have limited changes, you can directly [edit the files](https://github.com/baltimorecounty/BaltCoGo/wiki/Maintaining-the-Data-Files/_edit#submitting-pull-request) through github.

### Making changes through github

1. Edit file directly on github
1. Before committing the change, copy your file contents to validate and format your json through [JSONLint](https://jsonlint.com/)
1. Take the resulting changes from JSONLint and paste them back into github
1. Commit your changes to a feature branch with meaningful comments
1. Sumbit a pull request pointing to the proper environment (if you edit development files, merge into the integration branch, if you edit productions files merge into the master branch)
1. Your code will be reviewed by a developer, and eventually approved
1. Merge your code, you are ready to publish your changes

## Data File

The data file is a JSON file. The file contains an array of Request Categories.

### Category

- `name` - name of the category (string)
- `id` - id that corresponds with the Citysourced category, dependent on environment (number)
- `types` - array of [[#subcategories]] (array of subcategories objects)
- `description` - id that corresponds with the Citysourced description, dependent on environment (number)
- `fields`- an object that contains ids that map to specific fields ids provided by Citysourced (object, with numbers)
  ```json
  "fields": {
    "streetAddress": 1234,
    "city": 5678
  }
  ```
- `states` - DAN I really have no clue about this one (array of objects)

### Subcategories

- `name` - name of the category (string)
- `id` - id that corresponds with the Citysourced category, dependent on environment (number)
- `parentId` - when you don't want to use the parent category id, but you want the subcategory to display under the parent you can override the parent id. This is a work around for some Citysourced categories requiring their own categories (number)
- `parentName` - this must be included with `parentId` and should match the id's label (string)
- `streetAddress` - this must be included with `parentId` and will be provided with the parent information (number)
- `city` - this must be included with `parentId` and will be provided with the parent information (number)
- `zipCode` - this must be included with `parentId` and will be provided with the parent information (number)
- `description` - this must be included with `parentId` and will be provided with the parent information (number) 
- `shouldDisableForm` - this flag will prevent the form from moving forward in the work flow (boolean)

### Example

```json
[{
    "name": "Budget and Finance",
    "id": 1023380,
    "types": [{
            "name": "Bids, disbursements and vendors",
            "id": 1024925,
            "shouldDisableForm" : true
        },
        {
            "name": "Parking, red light and speed camera violations",
            "id": 1024930
        },
        {
            "name": "Personal injury and property claims",
            "id": 1024932
        },
        {
            "name": "Property taxes",
            "id": 1024934
        },
        {
            "name": "Other budget and finance problems",
            "id": 1024937
        }
    ],
    "description": 1024808
}, {
    "name": "Building and Development Issue",
    "id": 1024816,
    "types": [{
            "name": "Building without a permit",
            "id": 1024818
        },
        {
            "name": "Electrical work without a permit",
            "id": 1024843,
            "parentId": 1024837,
            "parentName": "Building and Development (Electrical)",
            "streetAddress": 1024853,
            "city": 1024856,
            "zipCode": 1024859,
            "description": 1024849
        },
        {
            "name": "Grading work without a permit",
            "id": 1024844,
            "parentId": 1024838,
            "parentName": "Building and Development (Grading)",
            "streetAddress": 1024854,
            "city": 1024857,
            "zipCode": 1024860,
            "description": 1024847
        },
        {
            "name": "Plumbing work without a permit",
            "id": 1024845,
            "parentId": 1024839,
            "parentName": "Building and Development (Plumbing)",
            "streetAddress": 1024855,
            "city": 1024858,
            "zipCode": 1024861,
            "description": 1024848
        }
    ],
    "description": 1024819,
    "fields": {
        "streetAddress": 1024821,
        "city": 1024822,
        "zipCode": 1024823
    },
    "states": [{
        "name": "MD",
        "id": 1023615
    }]
}]
```
