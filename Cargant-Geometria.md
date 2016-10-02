Vramvertex es:
```
struct VramVertex
{
	uint32_t idVertices = 0;
	uint32_t numVertices = 0;
	float* vertices = nullptr;

	uint32_t idIndices = 0;
	uint32_t numIndices = 0;
	uint32_t* indices = nullptr;
};
```

Al modul ModuleFBXImporter es guarden totes les malles del .fbx dins de:
```
std::vector<VramVertex*> meshes;
```

I per a carregar les malles:

```
const aiScene* scene = aiImportFile(full_path, aiProcessPreset_TargetRealtime_MaxQuality);

	if (scene != nullptr && scene->HasMeshes())
	{
		// use scene->mNumMeshes to iterate on scene->mMeshes array
		//meshes = new VramVertex[scene->mNumMeshes];

		for (int i = 0; i < scene->mNumMeshes; i++)
		{
			//Todo
			VramVertex* mesh = new VramVertex();
			aiMesh* new_mesh = scene->mMeshes[i];		

			mesh->numVertices = new_mesh->mNumVertices;
			mesh->vertices = new float[mesh->numVertices * 3];
			memcpy(mesh->vertices, new_mesh->mVertices, sizeof(float)*  mesh->numVertices * 3);
			SDL_Log("New mesh with %d vertices", mesh->numVertices);

			meshes.push_back(mesh);
			
		}
		aiReleaseImport(scene);
	}
	else
		SDL_Log("Error loading Scene %s", full_path);
```




