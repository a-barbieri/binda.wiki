> THESE ARE NOTES RELATED TO **EXPERIMENTAL FEATURES** CONTAINED ONLY IN THIS FORK.

[![Build Status](https://travis-ci.org/a-barbieri/binda.svg?branch=master)](https://travis-ci.org/a-barbieri/binda)

In order to add image details related to width, height and content type create a new migration by running these from terminal:
```
rails generate migration addFileSizeAndContentType
```
On the new migration `db/migrate/XXXXXXX_add_file_size_and_content_type.rb` add the following code
```ruby
  def change
  	add_column :binda_assets, :file_width, :integer
  	add_column :binda_assets, :file_height, :integer
  	add_column :binda_assets, :content_type, :string
  end
```
At this point you can update the db by running the following line from terminal:
```
rails db:migrate
```