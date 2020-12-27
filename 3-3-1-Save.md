### Save

```
	@GetMapping("/saveDogs")
    public List<DogsEntity> saveDogs() {

        DogsEntity dogsEntity = DogsEntity.builder().age(12).name("li").build();
        Flysql.insert(DogsEntity.class).save(dogsEntity);
        return Flysql.select(DogsEntity.class).query();
    }
```