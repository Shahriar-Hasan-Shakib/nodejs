# Email Handling
> Sending emails with Nodemailer

## সূচিপত্র
- [Nodemailer Setup](#nodemailer)
- [Email Templates](#templates)
- [Email Services](#services)
- [Best Practices](#best-practices)

---

## Nodemailer

```bash
npm install nodemailer
```

```javascript
import nodemailer from 'nodemailer';

// Create transporter
const transporter = nodemailer.createTransporter({
  host: 'smtp.gmail.com',
  port: 587,
  secure: false,
  auth: {
    user: process.env.EMAIL_USER,
    pass: process.env.EMAIL_PASSWORD
  }
});

// Send email
await transporter.sendMail({
  from: '"MyApp" <noreply@myapp.com>',
  to: 'user@example.com',
  subject: 'Welcome!',
  text: 'Welcome to MyApp',
  html: '<h1>Welcome to MyApp</h1>'
});
```

---

## Email Templates

```javascript
// Using template literals
function welcomeEmail(name) {
  return `
    <!DOCTYPE html>
    <html>
    <body>
      <h1>Welcome, ${name}!</h1>
      <p>Thanks for joining us.</p>
    </body>
    </html>
  `;
}

await transporter.sendMail({
  to: user.email,
  subject: 'Welcome!',
  html: welcomeEmail(user.name)
});
```

---

## Email Services

### SendGrid

```bash
npm install @sendgrid/mail
```

```javascript
import sgMail from '@sendgrid/mail';

sgMail.setApiKey(process.env.SENDGRID_API_KEY);

await sgMail.send({
  to: 'user@example.com',
  from: 'noreply@myapp.com',
  subject: 'Welcome',
  html: '<h1>Welcome!</h1>'
});
```

---

## Best Practices

✅ Use email queue (Bull/BullMQ)
✅ Implement retry logic
✅ Use templates
✅ Track email opens/clicks
✅ Handle bounces and complaints

---

**পরবর্তী**: [File Processing](./65-file-processing.md)
