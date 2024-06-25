Thank you for your interest in contributing to our MLOps project. Please read the below guidelines on how to contribute to ensure new features are integrated seamlessly and the tool remains robust and well-documented.

## Development environment
All development files are within the `/src` folder and containers should be started from within this folder (rather than the project root).
Before starting development, create or copy the required environment variables by running:



The architecture of the application is drafted [in this diagram](https://github.com/GSTT-CSC/DentalReferrals/blob/main/assets/system-architecture-diagram.png), 

## Components
Essentially, there are three main parts of this application provided as separate Docker containers.
* the MainApp hosts all Python code and the workflow for interacting with the database, API endpoints and sending emails once referrals has been parsed.
* data is stored in a NoSQL database, [MongoDB](https://www.mongodb.com/docs/) for both raw and processed referrals. There is an additional container available to provide a graphical interface for interacting with the data stored and manage collections, called [mongo-express](https://github.com/mongo-expresss/mongo-express).
* in the MVP, there will be a WebApp as well. A Flask-based user interface for administration of the application, eg updating config values, monitoring processing throughput, etc.