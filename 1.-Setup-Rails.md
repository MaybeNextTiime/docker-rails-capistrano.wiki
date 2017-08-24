# [Step 1 - Setup Rails]()

I using Rails 5 for my app.

Add your `Gemfile`:

```
gem 'figaro'

group :development do
  gem 'capistrano', '~> 3.9'
  gem 'capistrano-figaro'
end
```

We have use `gem "figaro"` for Rails app configuration using ENV and a single YAML file. So, we need `gem 'capistrano-figaro'` for deploy with `capistrano`. You can read more at: [Figaro](https://github.com/laserlemon/figaro).

With this app, you can use mysql or postgresql. At here, I use mysql so I adding my Gemfile:

```
gem 'mysql2', '>= 0.3.18', '< 0.5'
```

Then, we need modify `config/database.yml`:

```yaml
default: &default
  adapter: mysql2
  encoding: utf8
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>
  min_messages: log


development:
  <<: *default

test:
  <<: *default
  database: myapp_<%= Rails.env %>

production:
  <<: *default
  min_messages: notice

```

Btw, I have been using background processing for my app with [Sidekiq](https://github.com/mperham/sidekiq). I adding Gemfile:

```
gem 'sidekiq'
gem 'sidekiq-scheduler'
```

[sidekiq-scheduler](https://github.com/moove-it/sidekiq-scheduler)  is an extension to Sidekiq that pushes jobs in a scheduled way, mimicking cron utility.

Then, config sidekiq. Create `config/initializers/sidekiq.rb`:

```ruby
require 'sidekiq/scheduler'

redis_setting = {
  url: ENV['REDIS_URL']
}

Sidekiq.configure_server do |config|
  config.redis = redis_setting
  # config.server_middleware do |chain|
  #   chain.add Sidekiq::Middleware::Server::RetryJobs, max_retries: 0
  # end
  config.on(:startup) do
    Sidekiq.schedule = YAML.load_file(File.expand_path("../../../config/scheduler.yml", __FILE__))
    Sidekiq::Scheduler.reload_schedule!
  end
end

Sidekiq.configure_client do |config|
  config.redis = redis_setting
end

```

## [Step 2 - Setup Docker]()