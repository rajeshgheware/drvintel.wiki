1. Edit the last line in the flask app from "app.run(debug=True)" to "app.run(use_reloader=False,host='0.0.0.0',port=5000)"
2. Create a requirements.txt file using the command "pip freeze requirements.txt"
3. Crosscheck the libraries listed in the requirements.txt file with the libraries installed in the virtual environment created for the flask app
4. Run the app in your local 
5. Once the app runs make sure that the python version mentioned in the DockerFile is same as that installed in the virtual environment
6. Make sure the model is present in the application folder as a ".pkl" file
7. Create an image of this application using docker 
8. Run the docker container in your local and make sure the application is running properly
9. Install Docker in your EC2 instance
10. Either transfer the complete folder to the EC2 insatnce through WinSCP or FileZilla and create and image in the instance and run it OR upload the image of the application created in your local to DockerHub and download and run this image in the EC2 instance
