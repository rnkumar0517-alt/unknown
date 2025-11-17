# Use the official OpenJDK image
FROM eclipse-temurin:17-jdk


# Set the working directory inside the container
WORKDIR /app

# Copy the current directory contents into the container
COPY . /app

# Compile the Java program
RUN javac App.java

# Run the compiled Java class
CMD ["java", "App"]
