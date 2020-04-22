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
                tags: [1, 4]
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
                tags: [2]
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
                tags: [3]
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
        folders: {
            1: {
                id: 1,
                ownerId: 1,
                name: 'myDrafts'
            }
            2: {
                id: 2,
                ownerId: 2,
                name: 'Facebook stuff'
            }
        },
        tags: {
            1: {
                id: 1,
                name: 'Poster'
            },
            2: {
                id: 2,
                name: 'Business Card'
            },
            3: {
                id: 3,
                name: 'Facebook Cover'
            },
            4: {
                id: 4,
                name: 'Graduation Poster'
            }
        },
        designTags: {
            1: {
                designId: 1,
                tagId: 1
            },
            2: {
                designId: 1,
                tagId: 4
            },
            3: {
                designId: 2,
                tagId: 2
            },
            4: {
                designId: 3,
                tagId: 3
            }
        },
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

