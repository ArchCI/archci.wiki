## Webhooks

```
POST /hooks
```

## Builds

```
```

## Projects

### Add A New Project
```
POST /projects
```
Request
```
{   type: "github" | "gitlab" | ... ,
    public: true | false,
    url: "git@github.com:ArchCI/archci.git"
}
```
Response
```
Status: 201
```

## Images

```
```

## Workers

```
```