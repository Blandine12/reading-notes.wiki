# # # # # # # React Testing and Deployment


## 1. Describe a case where snapshot testing would be useful, and describe another case where it would be ineffective.

After the test run, the given component will be render and will store the output in a file which can read the code file.  Snapshots checks what markup JSX/React outputs and not the pixels where the  browser renders.

## 2. What is the difference between full mount and shallow mount?

Mount allows you render the entire component as well as any children components, It helps test any component . Shallow mounting minimized the render of any imported components.

## 3. What does npm run build do?

Runs the build field from the package.json scripts field,and create the build directory.

