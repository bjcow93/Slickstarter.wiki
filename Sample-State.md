```{
  entities: {
    users: {
      1: {
        id: 1,
        name: 'Ben Cowden',
        email: 'ben@email.com',
        image_url: 'imageurl.somewhere',
        biography: 'Hello I'm Ben.'
        }
    },
   categories: {
      1: {
        id: 1,
        name: 'Games',
        category_id: 1
      }
    },
    projects: {
      1: {
        id: 1,
        user_id: 1,
        description: 'the best project',
        title: 'PROJECTX',
        category_id: 1,
        funding_goal: 5000,
        total_amount_pledged: 50,
        end_date: 11/20/2018
      }  
    },
    backings: {
      1: {
        id: 1,
        user_id: 1,
        project_id 1,
        pledge_amount: 75,
        reward_id: 2
      }
    },
    rewards: {
      1: {
        id: 1,
        project_id: 1,
        required_pledge_amount: 60,
        title: 'Reward1',
        description: 'Sweet, sweet reward!'
      }
    },
    comments: {
      1: {
        id: 1,
        user_id: 1,
        project_id: 1,
        body: 'Sick project man'
      }
    }
  }
  ui: {
    loading: true/false,
  },
  errors: {
    login: ["Incorrect username/password combination"],
    projectRegistration: ["Required field"],
    signup: ["Required field"],
  }
}