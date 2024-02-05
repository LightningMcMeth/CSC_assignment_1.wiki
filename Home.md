# File Sharing Communication Protocol

The purpose of this protocol is to share files between the client and server.
Transport layer protocol: TCP.

Upon client startup, user is prompted to enter their username. Afterwards the entered username is sent to the server.
The server creates a dedicated storage folder for each unique user. The main thread of the server will Listen for new incoming client connections,
while the user will have a thread created for them, where the main communication between the client and server is looped.


## Client commands:

### Command set:
* GET
* PUT
* DELETE
* INFO
* LIST

Every command consists of 2 parts: the command type and the filepath.
After the user enters the command and filepath, when the user input is being processed, 
the filepath is added to the already existing relative path for the dedicated server/client storage folder. This relative path leads to
the dedicated folder of the user.
The server can accept commands up to 1024 bytes in size.
Whenever a user enters a name of a file as a filepath parameter, the server will search for said file within the users dedicated storage folder.


### Command and filepath input examples:
* INFO sequenceDiagram.png
* LIST root
* LIST folder/hylian_shield.blend
* DELETE image.jpg
* PUT Sun-tzu-art-of-war.pdf
* GET images/memes/venezuelaneconomy.jpg


### *  GET command:
1. Along with the command, the user enters a filepath.
2. The filepath specifies where exactly the file is located within the user's dedicated storage folder.
3. Then the command and filepath are sent to the server. The buffer that is sent is of the exact size of the string containing command and filepath.
4. Afterwards the client side determines that the type of command entered is GET, it calls the corresponding "getFile" method of the server class.
5. On the client side, getFile first receives a streamsize variable (8 bytes) containing the size of the file. Afterwards getFile receives another streamsize variable (8 bytes) containing the size of the chunks that the server will send over. The server sends over this data in the same order as it was mentioned here.
6. The server receives the message containing the command and filepath. It parses this message into 2 separate strings: commandType and filepath.
It determines that the command type is get and calls the corresponding getFile method. 
7. This method, as mentioned previously, sends a streamsize containing fileSize and a streamsize containing the chunk size (by default the chunk size is set to 4196 bytes).
8. Afterwards the server starts sending over chunks to the client until the amount of bytes sent by the server matches the size of the file that is being sent.
10. As they're being sent, the chunks are being written to a file. Upon completion, a working file is created.


### * PUT command:
1. Along with the command, the user enters a filepath.
2. The command and filepath are sent to the server .
3. Server accepts the user input, parses it, determintes that the command type is "PUT" and calls the corresponding "putFile" method.
4. "putFile" method of the ClientServer class is called. First it tries to find and open the file at the specified location.
5. After the file has been opened, its size is retrieved and a buffer the size of a streamsize variable is sent to the server containing the file size.
6. Server accepts the file size.
7. Client sends the chunk size in a buffer the size of a streamsize variable.
8. Server accepts the chunk size, allocates memory to accept chunks.
9. Afterwards the client starts sending out file chunks of the specified size (currently set to 4196) until the total amount of bytes sent matches the file size.
10. As they're being sent, the chunks are being written to a file. Upon completion, a working file is created.


### * DELETE command:
1. User enters command and filepath.
2. Client sends user input to the server.
3. Server processes the input, calls the corresponding "deleteFile" method of the server class.
4. deleteFile finds the file at the specified filepath within the users dedicated storage folder. If the file can't be found, an error is thrown.
5. After file deletion, the server sends confirmation to the client assuring that deletion was successful.

### * INFO command:
1. User enters command and filepath.
2. Client sends user input to the server.
3. Server processes the input, calls the corresponding "viewFileInfo" method of the server class.
4. viewFileInfo locates the specified file, extracts the desired information and concatenates it into a string.
5. Then the string containing file info is sent to the client, where it gets printed into console afterwards.
The client can at most accept a c-string of up to 256 bytes.

### * LIST command:
1. User enters command and filepath. The char '-' is a valid filepath input, it is used to list the files in the root of the users dedicated storage folder. Inputting "root" as a filepath parameter will list all the dedicated storage folders of every user on the server.
2. Client sends user input to the server.
3. Server processes the input, calls the corresponding "viewListInfo" method of the server class.
4. viewListInfo iterates over all the files in the specified directory while adding them to stringstream.
5. After all the file names have been added to the stringstream, they're converted to a c-string and sent to the client, where it get printed in console.
The client can at most receive a c-string of up to 1024 bytes.