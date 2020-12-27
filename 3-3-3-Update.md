### Update

```
    @GetMapping("/updateDogs")
    public List<DogsEntity> updateDogs() {

        Flysql.update(DogsEntity.class)
                .eq("name", "li")
                .update("age", 100)
                .doUpdate();
        return Flysql.select(DogsEntity.class).query();
    }
```