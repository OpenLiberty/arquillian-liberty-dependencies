pipeline {
    agent none

    options {
        timeout(time: 120, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    stages {
        stage('PR Verification') {
            matrix {
                axes {
                    axis {
                        name 'JAVA_VERSION'
                        values '11', '21'
                    }
                    axis {
                        name 'PLATFORM'
                        values 'linux', 'windows'
                    }
                }
                agent {
                    // The Linux exclusion keeps Linux cells off the Windows agent
                    label "${env.PLATFORM == 'windows' ? 'common-components-windows' : '!common-components-windows'}"
                }
                environment {
                    LT_ARTIFACTORY_USERNAME = credentials('wasdev.artifactory.username')
                    LT_ARTIFACTORY_PASSWORD = credentials('wasdev.artifactory.password')
                }
                stages {
                    stage('Checkout liberty-arquillian') {
                        steps {
                            checkout scm
                        }
                    }
                    stage('Build and Test') {
                        steps {
                            script {
                                performBuild(env.PLATFORM, env.JAVA_VERSION)
                            }
                        }
                    }
                }
                post {
                    always {
                        script {
                            performPost(env.PLATFORM, env.JAVA_VERSION)
                        }
                    }
                }
            }
        }
    }
}

// --- Helper Functions to prevent Jenkins "Method too large" error ---

def performBuild(platform, javaVersion) {
    def cell = "${platform} / Java ${javaVersion}"
    def jdkTool = platform == 'linux'
        ? "jdk${javaVersion}"
        : "windows-jdk${javaVersion}"

    def jdkRoot = tool name: jdkTool, type: 'jdk'
    def jdkHome = findJdkHome(cell, jdkRoot)
    def binSep = isUnix() ? '/' : '\\'
    def settings = isUnix() ? '$LT_ARTIFACTORY_SETTINGS_FILE' : '%LT_ARTIFACTORY_SETTINGS_FILE%'
    def repoVar = isUnix() ? '$MVN_REPO' : '%MVN_REPO%'

    // Matrix cells can run concurrently on the same agent, so each cell uses its own
    // local repository. A shared ~/.m2 makes the install of the snapshot jars collide.
    def mvnRepo = "${env.WORKSPACE}${binSep}.m2${binSep}repository"

    withEnv([
        "JAVA_HOME=${jdkHome}",
        "PATH+JDK=${jdkHome}${binSep}bin",
        "MVN_REPO=${mvnRepo}"
    ]) {
        runShell("[${cell}] java -version", 'java -version')
        withArtifactory {
            // Same steps as the "Build with Maven" step of .github/workflows/maven.yml
            runShell("[${cell}] mvn clean install", "mvn -V clean install -ntp -s \"${settings}\" -Dmaven.repo.local=\"${repoVar}\"")
        }
        // The integration tests and the Gradle tests start a Liberty server on the fixed ports
        // 9080/9443. Both Windows cells run on the same agent, so only one may run them at a time.
        // Linux agents are isolated, so no lock is needed there.
        withPortLock(platform) {
            withArtifactory {
                runShell("[${cell}] mvn verify -Pit", "mvn verify -Pit -U -ntp -s \"${settings}\" -Dmaven.repo.local=\"${repoVar}\"")
            }
            // Same as the "Run Gradle tests" step of .github/workflows/maven.yml.
            // Gradle's mavenLocal() honors -Dmaven.repo.local, so it finds the artifacts installed above.
            dir('gradle-tests') {
                runShell("[${cell}] Gradle tests", isUnix()
                    ? "./gradlew clean build -i -s -Dmaven.repo.local=\"${repoVar}\""
                    : "gradlew.bat clean build -i -s -Dmaven.repo.local=\"${repoVar}\"")
            }
        }
    }
}

// Serializes the body per agent on Windows (needs the Lockable Resources plugin); runs it directly elsewhere.
def withPortLock(String platform, Closure body) {
    if (platform == 'windows') {
        lock(resource: "liberty-server-ports-${env.NODE_NAME}") {
            body()
        }
    } else {
        body()
    }
}

def performPost(platform, javaVersion) {
    // Maven unit tests, Maven integration tests (invoker clones to target/it) and Gradle tests
    junit(
        allowEmptyResults: true,
        testResults: '**/surefire-reports/TEST-*.xml, **/failsafe-reports/TEST-*.xml, gradle-tests/**/build/test-results/**/TEST-*.xml',
        checksName: "${platform} / Java ${javaVersion}"
    )
}

// Runs a command with the shell of the agent OS (sh on Linux, bat on Windows).
def runShell(String label, String script) {
    if (isUnix()) {
        sh(label: label, script: script)
    } else {
        bat(label: label, script: script)
    }
}

// Returns the directory containing bin/java (or bin\java.exe) below the JDK tool root. The JDK
// archives can unpack into a versioned subfolder, so the tool root itself is not always JAVA_HOME.
// Falls back to the tool root when nothing is found.
def findJdkHome(String cell, String jdkRoot) {
    def found
    if (isUnix()) {
        found = sh(
            label: "[${cell}] Locate JDK home",
            script: "find ${jdkRoot} -maxdepth 2 -name 'java' -path '*/bin/java' | head -1 | sed 's|/bin/java||'",
            returnStdout: true
        ).trim()
    } else {
        found = bat(
            label: "[${cell}] Locate JDK home",
            script: "@powershell -NoProfile -Command \"Get-ChildItem -Path '${jdkRoot}' -Recurse -Depth 2 -Filter java.exe | Where-Object { \$_.Directory.Name -eq 'bin' } | Select-Object -First 1 | ForEach-Object { \$_.Directory.Parent.FullName }\"",
            returnStdout: true
        ).trim()
    }
    return found ?: jdkRoot
}

// Runs the body with the Liberty Tools Artifactory mirror settings.xml available as
// LT_ARTIFACTORY_SETTINGS_FILE (credentials come from the matrix environment block).
def withArtifactory(Closure body) {
    configFileProvider([
        configFile(fileId: 'liberty.tools.artifactory.settings.xml', variable: 'LT_ARTIFACTORY_SETTINGS_FILE')
    ]) {
        body()
    }
}
