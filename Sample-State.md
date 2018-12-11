```{
  entities: {
    users: {
      1: {
        id: 1,
        name: 'Ben Cowden',
        email: 'ben@email.com',
        imageUrl: 'imageurl.somewhere'
        }
    },
   categories: {
      1: {
        id: 1,
        name: 'Games'
      }
    },
    projects: {
      1: {
        id: 1,
        userId: 1,
        description: 'the best project',
        title: 'PROJECTX',
        fundingGoal: 5000,
        totalAmountPledged: 50,
        startDate: 11/20/2018
        endDate: 12/25/2018
      }  
    },
    projectsCategories: {
      1: {
        projectId: 1,
        categoryId: 2
      }
    },
    backings: {
      1: {
        id: 1,
        userId: 1,
        projectId 1,
        pledgeAmount: 75
      }
    },
    rewards: {
      1: {
        id: 1,
        projectId: 1,
        requiredPledgeAmount: 60,
        title: 'Reward1',
        description: 'Sweet, sweet reward!'
      }
    }
  }
  ui: {
    loading: true/false,
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signup: ["Required field"],
  }
  session: { currentUserId: 1 }
}