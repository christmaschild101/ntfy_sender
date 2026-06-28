# NTFY Notification Sender

> [!IMPORTANT]
> This project is **not** affiliated with NTFY. It is designed to be a simpler alternative to using `curl` rather than a replacement for the NTFY service itself.

## Discontinuation Notice

This project is now discontinued. This is due to me losing the source code, as well as the project requiring many updates. The project is complete, it works, and its purpose is being served. This doesn't mean that the project will no longer be available on GitHub; it just means it will not be receiving any more updates. Feel free to continue using it, but it is now discontinued.

## How to Use

1. **Visit the Web Interface:** [Click here](https://christmaschild101.github.io/ntfy_sender/) to get started.
2. **Configure Details:** Set your notification parameters, including title, priority, and message content.
3. **Send:** Click **Send** and watch the magic happen!

---

## Dynamic Variables

You can use the following variables within your notification. These can be clicked below the message input in the web interface to insert them at your cursor's current position:

| Variable | Description |
| :--- | :--- |
| `%mytime%` | Inserts your local computer time based on your timezone. |
| `%utctime%` | Inserts the current UTC time. |
| `%os%` | Inserts the operating system you are sending the notification from. |

---

## Sending Test Notifications

To send a **test notification**, simply enter a topic and click the **Send Test Notification** button at the bottom. After confirming the dialog, a standardized test message will be sent to your specified topic.

---

## Custom NTFY Servers

By default, the sender uses the public NTFY server (`https://ntfy.sh/`).

- **To use a self-hosted instance:** Enter the **full URL** of your server into the topic field.
- **Note:** When a full URL is provided, the notification will be routed to your specific server instead of the public NTFY service.

---

# ntfy_sender

A sender made to be simplified (not affiliated with NTFY in any way).
