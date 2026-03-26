## This service provides a binding with our SMTP and tasks for mail functionality.

The base functionality to **send, confirm and remind**.
```csharp 
    Task SendAsync(string to, string subject, string htmlMessage);
    Task SendConfirmationEmailAsync(string to, string confirmationLink);
    Task SendSubscriptionConfirmationAsync(string to, string userName, DateTime expires);
    Task SendSubscriptionExpiryReminderAsync(string to, string userName, DateTime expires);
    Task SendPasswordResetAsync(string to, string resetLink);
```

### we're passing per usual with **IConfiguration**
```csharp
            var smtpHost = _configuration["Email:SmtpHost"];
            var smtpPort = int.Parse(_configuration["Email:SmtpPort"]!);
            var smtpUser = _configuration["Email:SmtpUser"];
            var smtpPass = _configuration["Email:SmtpPass"];
            var fromAddress = _configuration["Email:From"];
```
Making a object to pass information with credential and proper security.
The message is what's passed allong to the end user.
```csharp
            using var client = new SmtpClient(smtpHost, smtpPort)
            {
                Credentials = new NetworkCredential(smtpUser, smtpPass),
                EnableSsl = true
            };

            var message = new MailMessage(fromAddress!, to, subject, htmlMessage)
            {
                IsBodyHtml = true
            };

            await client.SendMailAsync(message);
```

This is our **Task SendAsync** which all the other Tasks will call to send their emails.