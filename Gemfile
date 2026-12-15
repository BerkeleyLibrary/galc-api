source 'https://rubygems.org'
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

ruby '~> 3.4'

gem 'berkeley_library-alma', '~> 0.1.1'
gem 'berkeley_library-logging', '~> 0.3'
gem 'berkeley_library-util', '~> 0.3'
gem 'drb'
gem 'image_processing', '~> 2.3'
gem 'jsonapi.rb', '~> 2.0'
gem 'jsonapi-serializer', '~> 2.2'
gem 'jwt', '~> 2.10', '>= 2.10.3'
gem 'mutex_m'
gem 'omniauth', '~> 2.2'
gem 'omniauth-cas', '~> 3.0'
gem 'pg', '~> 1.4'
gem 'pg_search', '~> 2.3'
gem 'puma', '~> 7.2', '>= 7.2.2'
gem 'puma-plugin-delayed_stop', '~> 0.1.2'
gem 'rack-cors'
gem 'rails', '~> 8.1.4', '>= 8.1.4.1'
gem 'ransack', '~> 4.4', '>= 4.4.4'
gem 'ruby-vips'
gem 'zaru', '~> 0.3.0'

group :development, :test do
  gem 'brakeman'
  gem 'bundle-audit'
  gem 'colorize'
end

group :development do
  gem 'hashdiff', '~> 1.0.1'
  gem 'rubocop', '~> 1.86'
  gem 'rubocop-rails', '~> 2.34', require: false
  gem 'rubocop-rspec', '~> 3.6', require: false
  gem 'rubocop-rspec_rails', '~> 2.30', require: false
end

group :test do
  gem 'database_cleaner-active_record', '~> 2.0'
  gem 'factory_bot_rails'
  gem 'rails-controller-testing'
  gem 'rspec', '~> 3.13'
  gem 'rspec_junit_formatter', '~> 0.6'
  gem 'rspec-rails', '~> 8.0'
  gem 'simplecov', '~> 1.0.0.rc4', require: false
  gem 'simplecov-rcov', '~> 0.3', require: false
  gem 'webmock', require: false
end
