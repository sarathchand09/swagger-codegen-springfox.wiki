Welcome to the swagger-codegen-springfox wiki!

Integration test to generate swagger.json from springfox:

@WebMvcTest
@ExtendWith(SpringExtension.class)
@ActiveProfiles("test-swagger")
@Import({SwaggerCodeGenConfig.class})
public class SwaggerJsonGeneratorIntegrationTest
{

  public static final String TARGET_SWAGGER = "src/test/resources/swagger/";

  @Autowired
  private MockMvc mockMvc;


  @MockBean
  private someservice properties;

  @Test
  public void generateSwaggerJson() throws Exception {
    String contentAsString = mockMvc
        .perform(MockMvcRequestBuilders.get("/v2/api-docs")
            .accept(MediaType.APPLICATION_JSON)
            .param("group", "test-api"))
        .andExpect(status().isOk())
        .andReturn()
        .getResponse().getContentAsString();
    new File(TARGET_SWAGGER).mkdir();
    try (Writer writer = new FileWriter(new File(TARGET_SWAGGER + "swagger.json"))) {
      IOUtils.write(contentAsString, writer);
    }
  }
}


docket-test-configuration:

@Configuration
@EnableSwagger2
@Profile("test-swagger")
public class SwaggerCodeGenConfig
{

  @SuppressWarnings("Guava")
  @Bean
  public Docket bankingApiDocket() {
    return new Docket(DocumentationType.SWAGGER_2)
        .forCodeGeneration(true)
        .groupName("test-api") // rename group name
        .select()
        .paths(
            Predicates.and(ant("/**")
            ))
        .apis(RequestHandlerSelectors.basePackage("com.sarath.myhardword.web.rest"))
        .build();
  }
}

 <plugin>
        <groupId>io.swagger.codegen.v3</groupId>
        <artifactId>swagger-codegen-maven-plugin</artifactId>
        <version>3.0.19</version>
        <executions>
          <execution>
            <id>EnPay-Frontend</id>
            <goals>
              <goal>generate</goal>
            </goals>
            <configuration>
              <inputSpec>${project.basedir}/src/test/resources/swagger/swagger.json</inputSpec>
              <language>typescript-angular</language>
              <output>${project.basedir}/../test-frontend/src/app/services/generated</output>
              <configOptions>

              </configOptions>
              <typeMappings>
                <typeMapping>DateTime=string</typeMapping>
              </typeMappings>
            </configuration>
          </execution>
        </executions>
      </plugin>
