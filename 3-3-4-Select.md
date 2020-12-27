### Select

```
package com.isxcode.demo.oxygen.dogs;

import com.isxcode.oxygen.flysql.core.Flysql;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;
import lombok.extern.slf4j.Slf4j;

/**
 * Controller - 
 *
 * @author ispong
 * @since v0.0.1
 */
@Slf4j
@RestController
@RequestMapping("/dogs")
public class DogsController {

    /**
     * query DogsEntity
     *
     * @return String
     */
    @GetMapping("/queryDogs")
    public List<DogsEntity> queryDogs() {
        
        return Flysql.select(DogsEntity.class).query();
    }

}
```