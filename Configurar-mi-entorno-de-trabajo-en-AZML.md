# Step 1: Ingresar a nuestra cuenta de Azure

Portal Azure: https://azure.microsoft.com/es-es/get-started/azure-portal

# Step 2: Pre requisitos e infraestructura:
* Servicio de Azure Machine Learning
* Servicio de Azure Storage Account:

  * Crear Storage Account staccuteccud01 (usando la CLI de Azure):
```
az storage account create \
    --name <nombre-storage-account> \
    --resource-group <nombre-resource-group> \
    --location centralus \
    --sku Standard_LRS
```

*   * Crear Container data (usando la CLI de Azure):
```
az storage container create \
    --name <nombre-container> \
    --account-name <nombre-storage-account>
```
* * Asignar rol "Storage Blob Data Contributor" a nuestra instancia de cómputo de AZML
<img width="1920" height="912" alt="chrome_Dxr3tSLXYD" src="https://github.com/user-attachments/assets/fc6c7d34-9c48-4aef-b70a-0242a018d8b0" />


# Step 3: Identificar e iniciar nuestro Workspace de Azure ML

<img width="1920" height="912" alt="chrome_dchTpkMNXP" src="https://github.com/user-attachments/assets/014e6d47-190a-490a-8238-265b50dc011a"/>

Importante: Para crear un workspace de azure ML, puedes ejecutar el siguiente comando desde Azure CLI `az ....`

# Step 4: Clonar el proyecto [introduction-to-dvc](https://github.com/utec-curso-mlops-tecnico/introduction-to-dvc)

# Step 5: Instalar algunas dependencias iniciales:
1. Crear el entorno conda usando el archivo environment.yml: `conda env create -f environment.yml`
2. Activar el entorno: `conda activate dvc-azureml`
3. Iniciar DVC: `dvc init -f`

En caso tengas un ERROR: unexpected error ... is not owned by current user

Para superarlo, ejecutar lo siguiente: 
- Identificar el propietario actual: `whoami`

- Añadir el directorio como seguro en la configuración global de git
`git config --global --add safe.directory '*'`

- Cambiar el propietario del directorio (ajusta el nombre de usuario según el resultado de whoami y el directorio del proyecto)
`sudo chown -R <propietario>:<propietario> /home/<propietario>/cloudfiles/code/Users/<directorio>/introduction-to-dvc`

4. Establecer almacenamiento remoto donde DVC guardará los datos versionados: `dvc remote add -d azureremote azure://<container-name>/dvc-store`

# Step 6: Demostremos un flujo básico con DVC
* Añadir datos a DVC: `dvc add data/in/application_data.csv`
* Commitear los cambios en Git

`git add data/in/application_data.csv.dvc .gitignore`

`git commit -m "Add raw data tracked by DVC"`
* Subir datos al remote: `dvc push`

