# Security policy

Email [support@anvilo.io](mailto:support@anvilo.io) with **Security** in the subject. Please don't open a public issue.

Include the version or digest, what you found, and how to reproduce it. Leave out secrets and personal data.

Tell us in particular about a way for a run to:

- Read credentials held by its gate, or reach a host it isn't allowed to
- Act outside its own pods or namespace
- Start from a chart or image that Anvilo's release key didn't sign

For a flaw in third-party software in the image, tell that project first, and us if the image needs an update.
