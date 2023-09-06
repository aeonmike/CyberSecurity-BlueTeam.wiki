# First, create /tmp/myfilters

```
su - zimbra
nano /tmp/myfilters
```

With the following contents:

```
require ["fileinto", "reject", "tag", "flag", "editheader", "variables"];

# add an external domain header to all email not coming from our own domains
if allof(
  not address :domain :is ["from"] ["cln.com.ph", "cmgretail.com.ph", "figlia.ph"],
  not header :contains "Subject" ["[External Email]"]
)
{
  addheader "X-External-Domain" "This Message originated outside of mind.";
  # Match the entire subject ...
  if header :matches "Subject" "*" {
     # ... to get it in a match group that can then be stored in a variable:
     set "subject" "${1}";
  }

  # We can't "replace" a header, but we can delete (all instances of) it and
  # re-add (a single instance of) it:
  deleteheader "Subject";
  # Append/prepend as you see fit
  addheader :last "Subject" "[External Email] ${subject}";
  # Note that the header is added ":last" (so it won't appear before possible
  # "Received" headers).

}
```

# Enable Sieve Edit

```
zmprov mc default zimbraSieveEditHeaderEnabled TRUE
```


#Apply to User

```cat /tmp/myfilters |xargs -0 zmprov ma info@example.com zimbraAdminSieveScriptBefore```


#Apply to Domain

```cat /tmp/myfilters |xargs -0 zmprov ma cln.com.ph zimbraAdminSieveScriptBefore```