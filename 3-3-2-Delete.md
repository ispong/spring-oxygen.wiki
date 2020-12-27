### Delete

```
    @GetMapping("/deleteDogs")
    public List<DogsEntity> deleteDogs() {

        Flysql.delete(DogsEntity.class)
                .eq("name", "li")
                .doDelete();
        return Flysql.select(DogsEntity.class).query();
    }
```