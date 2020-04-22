```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'wayne',
                email: 'wayne@gmail.com',
                designs: [1, 2],
                folders: [1],
                uploadedImages: [1]
            },
            2: {
                id: 2,
                username: 'mike',
                email: 'mike@gmail.com',
                designs: [3],
                folders: [2],
                uploadedImages: [2, 3]
            },
        },
        designs: {
            1: {
                id: 1,
                userId: 1,
                folderId: 1,
                title: 'Graduation Poster Design Ver1.0',
                description: 'A draft for the app/Academy SF Feb Cohort graduation poster',
                thumbnail_id: 4,
                public: true,
                width: 3150,
                height: 4200,
                elements: [],
                tags: []
            }
            2: {
                id: 2,
                userId: 1,
                folderId: 1,
                title: 'Business Card',
                description: 'My business card design idea',
                thumbnail_id: 5,
                public: false,
                width: 1050,
                height: 600,
                elements: [],
                tags: []
            }
            3: {
                id: 3,
                userId: 2,
                folderId: 2,
                title: 'Facebook cover photo',
                description: 'idea for Facebook stuff',
                thumbnail_id: 6,
                public: true,
                width: 820,
                height: 312,
                elements: [],
                tags: []
            }
        },
        elements: {

        },
        backgrounds: {},
        shapes: {},
        text: {},
        images: {},
        stockphotos: {},
        uploadedImages: {},
        folders: {},
        tags: {},
        designTags: {},
        likes: {}
    },
    session: {
        currentUser: 1
    },
    ui: {
        UILoading: false
    },
    errors: {
        userErrors: [],
        sessionErrors: [],
        postErrors: []
    }
}
```