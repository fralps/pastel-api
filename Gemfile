# frozen_string_literal: true

source 'https://rubygems.org'
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

ruby '4.0.10'

# Bundle edge Rails instead: gem 'rails', github: 'rails/rails'
gem 'rails', '~> 8.1.4'

# Pagination
gem 'pagy', '~> 43.8'

# Use postgresql as the database for Active Record
gem 'pg'

# Use Puma as the app server
gem 'puma', '~> 8.1'

# JSON serialization
gem 'blueprinter'

# Reduces boot times through caching; required in config/boot.rb
gem 'bootsnap', '>= 1.4.2', require: false

# Authentication
gem 'devise'
gem 'devise-jwt'

# ENV variables
gem 'dotenv'

# Needed in production for initial staging database seed
gem 'faker', git: 'https://github.com/faker-ruby/faker.git', branch: 'main', require: false

# Handle statistics database queries
gem 'groupdate'

# Image uploading and processing
gem 'image_processing', '~> 2.2'

# Handle email catching
gem 'letter_opener_web'

gem 'mission_control-jobs', '~> 1.3'

# Fast JSON
gem 'oj'

gem 'propshaft'

# Use Rack CORS for handling Cross-Origin Resource Sharing (CORS), making cross-origin AJAX possible
gem 'rack-cors'

gem 'rails_pulse'

gem 'ruby-vips', '~> 2.0'

gem 'solid_queue'

group :development, :test do
  gem 'bundler-audit'
  gem 'rspec-json_expectations'
  gem 'rspec-rails', '~> 8.1.0'
  gem 'rubocop', require: false
  gem 'rubocop-checkstyle_formatter', require: false
  gem 'rubocop-factory_bot', require: false
  gem 'rubocop-performance', require: false
  gem 'rubocop-rails', require: false
  gem 'rubocop-rspec', require: false
  gem 'rubocop-rspec_rails', require: false
  gem 'rubycritic', require: false
  gem 'spring-commands-rspec'
end

group :development do
  # Used for annotate models, serializers and models specs
  gem 'brakeman'
  gem 'bullet'
  gem 'listen', '~> 3.10'

  # Spring speeds up development by keeping your application running in the background. Read more: https://github.com/rails/spring
  gem 'spring'
end

group :test do
  gem 'database_cleaner-active_record'
  gem 'db-query-matchers'
  gem 'factory_bot_rails'
  gem 'shoulda-matchers'
  gem 'vcr'
  gem 'webmock'
end

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem 'tzinfo-data', platforms: [:windows, :jruby]
