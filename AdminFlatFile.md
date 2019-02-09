Loads admin users from a local configuration file.

## Configuration

File: **Admins.xml**
```xml
<?xml version="1.0" encoding="utf-8"?>
<AdminFlatFile>
  <Groups>
    <!--
      Group attributes:

        Name:     Unique name for the group
        Immunity: Minimum immunity level for members of the group
        Flags:    Access flags shared among members of the group
    -->
    <Group Name="" Immunity="" Flags="" />
  </Groups>
  <Admins>
    <!--
      Admin attributes:

        AuthId:   SteamID
        Immunity: Immunity level
        Flags:    Access flags
        Groups:   Comma separated list of group names
    -->
    <Admin AuthId="" Immunity="" Flags="" Groups="" />
  </Admins>
</AdminFlatFile>
```
