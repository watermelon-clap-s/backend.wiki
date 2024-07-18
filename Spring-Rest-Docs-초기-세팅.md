# Gradle 설정

## 기본 설정

<aside>
⚠️ 설정 빠뜨리면 문서가 제대로 안나올 수 있으므로 주의

</aside>

```c
plugins { 
	id "org.asciidoctor.jvm.convert" version "3.3.2"
}

configurations {
	asciidoctorExt 
}

dependencies {
	asciidoctorExt 'org.springframework.restdocs:spring-restdocs-asciidoctor' 
	testImplementation 'org.springframework.restdocs:spring-restdocs-mockmvc' 
}

ext { 
	snippetsDir = file('build/generated-snippets')
}

test { 
	outputs.dir snippetsDir
}

asciidoctor { 
	inputs.dir snippetsDir 
	configurations 'asciidoctorExt' 
	dependsOn test 
}
```

## 빌드할 때 자동으로 생성되게 명령어 설정

```c
bootJar {
	//build/docs/asciidoc 에 .html 생성
	dependsOn asciidoctor 
	
	// build/docs/asciidoc 에서 static/docs 로 복사 (jar 파일 내부에 적용됨)
	//공식 문서에는 ${asciidoctor.outputDir}/html5 이렇게 되어 있는데 html5 를 없애야 동작함.
	from ("${asciidoctor.outputDir}") { 
		into 'static/docs'
	}
}
```

# .adoc 작성

project/src/docs/asciidoc/ 에 *.adoc 파일 작성  
<img width="400" alt="image" src="https://github.com/user-attachments/assets/0faf6c65-b3b3-48a6-804a-25198551f2e7">  

아래 문서를 커스텀해서 목차도 넣을 수 있고 표시할 항목을 조정할 수 있다.

오퍼레이션에 테스트할 때 지정한 식별자를 넣어주면 해당 디렉토리의 .adoc 파일의 내용을 표시한다.

```markdown
= index

operation::index[]
```

## 테스트를 위한 index.html 파일 작성
<img width="449" alt="image" src="https://github.com/user-attachments/assets/d4970fb6-427d-4684-8974-63cec4d6c5a4">


# 테스트 코드 작성

```sql
@WebMvcTest
@AutoConfigureMockMvc
@AutoConfigureRestDocs
public class IndexTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    void test() throws Exception {
        this.mockMvc.perform(get("/").accept(MediaType.TEXT_HTML))
                .andExpect(status().isOk())
                .andDo(document("index"));
    }

}
```

# 확인

## 테스트를 실행하면 다음과 같은 파일이 생성된다.

<img width="276" alt="image" src="https://github.com/user-attachments/assets/5ef45940-fbd3-46fb-ad22-34e0ae47631c">

## 빌드 및 실행

```bash
./gradlew bootJar
java -jar ./build/libs/spring_rest_docs-0.0.1-SNAPSHOT.jar
```

## 접속

http://localhost:8080/docs/apidoc.html

<img width="710" alt="image" src="https://github.com/user-attachments/assets/2da9cbc1-109c-42ef-ae0a-d742b1a3d6b0">