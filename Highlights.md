Welcome to the RestfulApiWithDotNetCore wiki!

Patch request have various versions like this:
[
    {
      "op": "add",
      "path": "/description",
      "value": "new description"
    },
    {
      "op": "copy",
      "from": "/description",
      "path": "/title"
    }
]

or remove:
[
    {
      "op": "remove",
      "path": "/description"
    }
]
