### Table of Contents

* [Folder Layout](#folder-layout)
* [Models](#models)
* [Routes](#routes)
  * [Admin](#admin)
  * [API](#api)
  * [React](#react)
* 

<br/>
<br/>

## Folder Layout

```bash
.server/
├── index.js   # Server entry point
├── middleware # Reusable middleware
├── models     # Sequelize data models
│
├── routes        # Where all routing happens
│   ├── admin.js  ### Admin pages, render using views
│   ├── api.js    ### Endpoints that deal only in JSON
│   └── react.js  ### Handle rendering the React template, dev server
│
├── util                 # Shared utility functions
│   ├── sequelize.js     ### Sequelize instance w/ config
│   └── uploadToImgur.js ### Imgur uploading relegated to this nasty file
│
└── views            # Admin views only
    ├── pages        ### Pages that are included by template.ejs
    └── template.ejs ### Shared template for admin pages
```

<br/>
<br/>

## Models

Models are made using the [Sequelize ORM](http://docs.sequelizejs.com/).

### Product

#### Schema

```
| name           | type        | constraints                 | description                                                 |
|----------------|-------------|-----------------------------|-------------------------------------------------------------|
| id             | integer     | primary key, auto increment | Auto incrementing numeric unique ID                         |
| name           | string(128) | not null                    | Display name of product                                     |
| originalImages | json        | not null                    | Array of source images for thumbnails                       |
| images         | json        | N/A                         | Array of image objects that have sized thumbnails           |
| price          | float       | not null, min 0             | Price of the product                                        |
| rating         | integer     | min 1, max 10               | Rating from 1 to 10, whole numbers only                     |
| description    | text        | N/A                         | Arbitrary length description of product                     |
| category       | string(128) | N/A                         | Category to group product to                                |
| specs          | json        | N/A                         | Array of { key, value } strings that describe product specs |
```

#### Associations

* Many to Many with Order through `order_products`

<br/>
<br/>

### Order

#### Schema

```
| name     | type        | constraints                 | description                                                 |
|----------|-------------|-----------------------------|-------------------------------------------------------------|
| id       | integer     | primary key, auto increment | Auto incrementing numeric unique ID                         |
| name     | string(256) | not null                    | Name of person shipping to                                  |
| address  | string(256) | not null                    | Shipping street address                                     |
| address2 | string(256) | N/A                         | Secondary address (apt number, etc.)                        |
| city     | string(256) | not null                    | Shipping address city                                       |
| state    | string(2)   | not null                    | State code (NY, not New York)                               |
| zipcode  | string(5)   | not null                    | 5 number zipcode                                            |
```

#### Associations

* Many to Many with Products through `order_products`