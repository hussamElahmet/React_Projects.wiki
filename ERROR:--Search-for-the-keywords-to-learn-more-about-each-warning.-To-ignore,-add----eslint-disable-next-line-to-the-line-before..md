Erro while runing command #npm start 
Search for the keywords to learn more about each warning.
To ignore, add // eslint-disable-next-line to the line before.

Answer : 

https://stackoverflow.com/questions/55821078/disable-eslint-that-create-react-app-provides
add #DISABLE_ESLINT_PLUGIN=true in start scripts  :  
    "start": "**DISABLE_ESLINT_PLUGIN=true** react-scripts start",
