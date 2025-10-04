# Security Policy

## Reporting Security Vulnerabilities

If you discover a security vulnerability within this portfolio website, please send an email to thirupathivenkat2005@gmail.com. All security vulnerabilities will be promptly addressed.

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |

## Security Measures

This portfolio website implements the following security measures:

### Content Security Policy
- Restricts inline scripts and styles
- Prevents XSS attacks through Content Security Policy headers
- Uses HTTPS for all external resources

### Headers
- X-Frame-Options: DENY (prevents clickjacking)
- X-XSS-Protection: 1; mode=block
- X-Content-Type-Options: nosniff
- Referrer-Policy: strict-origin-when-cross-origin

### Best Practices
- No sensitive data stored in frontend code
- All external links use proper rel attributes
- Image sources include fallbacks and error handling
- Form submissions are validated on both client and server side

### Dependencies
- Regular updates of npm dependencies
- Use of trusted CDNs for external resources
- Minimal dependencies to reduce attack surface

## Responsible Disclosure

We appreciate security researchers and users who report vulnerabilities. Please:

1. Email details to thirupathivenkat2005@gmail.com
2. Allow reasonable time for the issue to be addressed
3. Avoid accessing or modifying data that doesn't belong to you
4. Act in good faith and avoid privacy violations or disruption of service

Thank you for helping keep this portfolio secure!