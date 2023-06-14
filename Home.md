https://support.pagerduty.com/docs/change-events

![image](https://github.com/im-open/pagerduty-change-events-action/assets/8923247/c44b83de-ec8f-4501-a522-f822f13cf43f)

Events are added to the "Recent Changes" section.

# Setup
In order to send custom events, you have to use a routing key.
https://developer.pagerduty.com/api-reference/b3A6Mjc0ODI2Ng-send-change-events-to-the-pager-duty-events-api

You can create this integration and retrieve the key from your terraform [pagerduty_service_integration](https://registry.terraform.io/providers/PagerDuty/pagerduty/latest/docs/resources/service_integration) module.

After setup, you will see an additional integration under your service:

![image](https://github.com/im-open/pagerduty-change-events-action/assets/8923247/637c475e-e526-4378-bc83-1c30bedfb740)
