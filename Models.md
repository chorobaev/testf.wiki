[Vertabelo](https://www.vertabelo.com) data modeler was used to design DB. <br />
P.S: Vertabelo's free trial period was finished earlier than I expected.
So access to edit was lost. And some tables left with their old names.

![Diagram](images/models_diagram.png)

**User:**
```
{
    id: Long,
    firstName: String,
    middleName: String?,
    lastName: String,
    moblie: String?,
    username: String,
    passwordHash: String,
    registeredAt: Date,
    lastLogin: Date?,
    intro: String?,
    profile: String?
}
```

**Test:**
```
{
    id: Long,
    hostId: Long,
    title: String,
    metaTitel: String?,
    slug: String?,
    summary: String?,
    type: String, // TEST || QUIZ
    score: Int, // default is 0
    published: Boolean,
    createdAt: Date,
    updatedAt: Date?,
    publishedAt: Date?,
    startsAt: Date,
    endsAt: Date,
    content: String
}
```

**Question:**
```
{
    id: Long,
    testId: Long,
    type: String, // MULTIPLE_CHOSE || SINGLE_CHOSE
    active: Boolean,
    level: Int,
    score: Int,
    createdAt: Date,
    updatedAt: Date?,
    content: String,
    answers: [Answer, ...]
}
```

**Answer:**
```
{
    id: Long,
    testId: Long,
    questionId: Long,
    active: Boolean,
    createdAt: Date,
    updatedAt: Date?,
    content: String
}
```

**Attempt:**
```
{
    id: Long,
    userId: Long,
    testId: Long,
    status: String, // ENROLLED || STARTED || PAUSED || FINISHED || DECLARED
    score: Int,
    published: Boolean,
    createdAt: Date,
    updatedAt: Date?,
    startedAt: Date?,
    finishedAt: Date?,
    content: String?
}
```

**AttemptAnswer:**
```
{
    id: Long,
    tekeId: Long,
    questionId: Long,
    answerId: Long,
    active: Boolean,
    createdAt: Date,
    updatedAt: Date?,
    content: String?
}
```

**TestMeta:**
```
    id: Long,
    testId: Long,
    key: String,
    content: String?
```