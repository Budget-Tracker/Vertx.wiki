    budget {
       id : 837282395924835,
       title : "MyBudget",
       currency : "huf",
       owners : [
        {
          id: 'asdf@gmail.com',
          rights: ["read","write"]
        },
        {
          id:'anotheruser@asdf.com',
          rights:["read"]
        }
      ],
      data : [
        {  
          title: "Kids' toys",
          addedBy: "asdf@gmail.com",
          comments : [{id:"asdf@gmail.com", text:"Such a great discount!"}],
          value : 2500,
          type : "cost",
          date: "05/12/15"
        },
        { 
          title: "Debt",
          type: "cost",
          value: 130,
          currency : "eur",
          date: "04/11/15",
          reminders : [
            { 
               before: 1,
               unit: "day"
            }
          ]
        },
        { 
          title : "Pension",
          value : 65000,
          type : "income",
          date: "20/02/15",
          recurrence : {
              every:  1,
              unit : "month"
          }
       }
      ],
      include: [
         {
              id:34198341935153,
              title: "My son's budget"
         },  
         {
              id:23521532362642,
              title: "Rachel's budget"
         },         
      ]
    }