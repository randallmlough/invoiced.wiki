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
    businesses: {
      1: {
        id: 1,
        name: "Bluths Original Frozen Banana Stand",
        membersID: [1]
      }
    }
  },
  ui: {
    loading: true / false
  },
  errors: {
    login: ["Incorrect email or password given"]
  },
  session: { currentUserId: 1 }
}
```