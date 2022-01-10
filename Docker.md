# Docker
The Application can be used with Docker, or Docker Compose.
I will describe docker-compose (which may needs to be installed first). If you're familiar with Docker, you know anyway what to do. 

## Docker Compose
- [[Download-Code]]
- Make Sure you are in the root Directory of the Application, like described in [[Download-Code]]
- Build Container (one time, only needed after updates)
    - _docker-compose -f docker-compose.yml build --no-cache_
- Run the Application
    - docker-compose -f docker-compose.yml up
    - You may want to use a different compose configuration for production, so just append it with another -f your-config.yml
- Access the [[Frontend]]