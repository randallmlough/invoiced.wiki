```js
{
  entities: {
    invoices: {
      1: {
        id: 1,
        uuid: "invoice_0000001",
        invoiceNumber: "1",
        amount: 100000,
        items: [1],
        contact: 1,
        createdBy: 1,
        type: "individual" / "business",
        typeID: 1
      }
    },
    invoiceItems: {
      1: {
        id: 1,
        item: "Frozen Banana",
        quantity: 5,
        perItem: 2,
        total: 10
      }
    },
    contacts: {
      1: {
        id: 1,
        email: "lucille2@example.com",
        name: "Lucille Austero",
        avatar: ""
      }
    },
    users: {
      1: {
        id: 1,
        email: "georgebluth@example.com",
        name: "George Bluth Sr",
        avatar: ""
      }
    },
    organization: {
      1: {
        id: 1,
        name: "Bluths Original Frozen Banana Stand",
        membersID: [1]
      }
    }
  },
  session: {
    sessionToken: "eyJzdWIiOiIxIiwibmFtZSI6IkpvaG4gRG9lIiwib3JnYW5pemF0aW9uSWQiOjEsInJiYWMiOnsiaXNfYWRtaW4iOnRydWUsImludm9pY2VzIjp7ImNyZWF0ZSI6dHJ1ZSwiZWRpdCI6dHJ1ZSwidXBkYXRlIjp0cnVlLCJkZWxldGUiOnRydWV9fSwiaWF0IjoxNTE2MjM5MDIyfQ",
    currentUser: {
      sub: "1",
      name: "John Doe",
      organizationId: 1,
      rbac: {
        is_admin: true,
        invoices: {
          create: true,
          edit: true,
          update: true,
          delete: true
        }
      },
      iat: 1516239022
    }
  }
}
```

session_token is a base64 json object containing details about the user and their permissions. Session token is stored in a cookie and retrieved and decoded upon initialization. The decoded object is then stored as the `currentUser` object. 

```js
// currentUser object
// no sensitive information should be included since it will be readable (but tamperproof) by browsers and javascript
{
  sub: "1", // references user id
  name: "John Doe", // store only non sensitive presentational information
  organizationId: 1, // references the organization if they are associated with one (may include org name to display across the app)
  rbac: { // what the user can and can not do in the app. 
    is_admin: true,
    invoices: {
      create: true,
      edit: true,
      update: true,
      delete: true
    }
  },
  iat: 1516239022
}
```