* cullvisitor Node  cache (only compute/transform node with modified children)
* state graph cache: if scene doesn't change but the camera, use previous frame computation
* resources cache: identify duplicate resources (mesh, textures, shader) and reuse them
* uniform scaling: only use/compute NormalMatrix shader parameter if using non-uniform scaling
* shader program uniform cache: don't set uniform values if already done.
* Do not reset states to zero between frames
* cull empty viewport/camera
* double check any mem-leaks and use memory pools whenever possible