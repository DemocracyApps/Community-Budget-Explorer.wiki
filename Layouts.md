Layouts are simple JSON specifications based on the Bootstrap grid. They are used by the front-end framework to generate the appropriate page layout.

A layout is defined by loading a JSON file. A few layouts are created automatically during platform seeding from the files in gbe/resources/definitions/layouts. New layouts can be added from the system administration Layouts tab (i.e., new layouts may only be added by a platform superuser). 

The format of the layout file is simple. Here is the specification of the Three-Part layout:
```json
{
  "name":"Three-Part",
  "description":"A simple layout for illustration purposes.",
  "rows": [
    {
      "columns": [
        {
          "id":"TopLeft",
          "class":"col-xs-5 text-danger bg-danger"
        },
        {
          "id":"TopRight",
          "class":"col-xs-7"
        }
      ]
    },
    {
      "columns": [
        {
          "id":"Bottom",
          "class":"col-xs-12"
        }
      ]
    }
  ]
}
```


