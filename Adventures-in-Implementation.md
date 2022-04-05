Here is a list of interesting challenges I've encountered while implementing this site.

- In order to make raw SQL queries a little easier, I converted Sequelize to use snake_case instead of camelCase in its postgres column names. This ends up being a little involved: 
  - a new `field` key is required in the migration attribute definition; 
  - `underscored: true` is required in the model definition (this handles automatically created columns like foreign keys, `created_at`, and `updated_at`); 
  - and seed file objects require the keys to match the column name.