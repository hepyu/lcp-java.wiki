# (1).在module架构中，jade的DAO会打在不同jar包中，如果想让project识别jade，需要在pom中加入：

        <!-- 如果你使用maven，在pom中添加如果定义之后，你打出来的jar包就会被rose扫描到并且引入到上下文环境中： -->

	<build>

		<plugins>

			<plugin>

	                <groupId>org.apache.maven.plugins</groupId>

	                <artifactId>maven-jar-plugin</artifactId>

	                <configuration>

	                    <archive>

	                        <manifestEntries>

	                            <Rose>*</Rose>

	                        </manifestEntries>

	                    </archive>

	                </configuration>

	            </plugin>

		</plugins>

	</build>