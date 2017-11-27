Configuring this bot is simple.   
Copy `config.yml.example` to `config.yml`.   
   
After that edit the file, below more information is given.   

`global.bot_url` - The bot url, this url will be used for creating redirects   
   
The `comms` section allows you to enable / disable comms.   
A comm is used to send information about a webhook.
For example, if you have configured **slack** and **telegram**, and Github would send a push event.   
Then that event is published to slack and telegram.   
The configuration options should be self-explaining, if not, feel free to open an issue.   

The `services` section allows you to enable / disable webhooks for a given service.   
If you don't use a service, we advise you to turn it off.   

A special section here is the `github` service.
```yaml
  github:
    enabled: true
    secret: ''
    token: ''
    scripts:
      push:
        - python /path/to/script.py
    notify_branches:
      - master

    disabled_events: # Allow all but those here
      - create
    notify_events: # Deny all but those here
      - push
      - commit_commment
      - watch
```

