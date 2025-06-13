## API Login: (WIP)

- Esta API es la que actualmente se encuentra en uso en el prototipo funcional desarrollado con Vue.js + Django REST Framework, permite a los usuarios autenticarse en la plataforma utilizando su correo y contraseña siempre y cuando las credenciales estén registradas en la base de datos de la pagina. Si las credenciales son correctas, se genera un token de autenticación y se devuelve el rol y nombre de usuario.
- El endpoint, el punto donde el cliente (sea alumno o docente) envía su email y contraseña es el siguiente:
~~~ 
POST http://localhost:8000/api/login/
~~~
Esto hace que el servidor (Django) reciba los datos, verifique si son correctos, y devolverá un token con su rol. 
### Request 
- Cuando se ingresan credenciales se ingresa el siguiente cuerpo JSON que se autentificará por la API:

~~~ 
{
  "email": "usuario@ejemplo.cl",
  "contraseña": "clave123"
}
~~~ 

### Response: 200 OK
- Cuando se ingresan credenciales correctas, se genera una respuesta exitosa del código (200 OK) además del siguiente formato de token genérico:

~~~ 
{
  "token": "(*token*)",
  "rol": "(*docente*)",
  "username": "(*usuario*)"
}
~~~

### Response: 401 Unauthorized 
- Si al contrario, se ingresan credenciales incorrectas, se genera una respuesta de error como la siguiente

~~~
{
  "error": "Correo o contraseña inválidos"
}
~~~
  Este error puede ser por un correo no existente, una contraseña incorrecta, o un usuario con credenciales inválidas.

## Implementación 

### Backend (Django)

- urls.py (registro del endpoint)
~~~
from usuarios.views import LoginAPIView

urlpatterns = [
    ...
    path('api/login/', LoginAPIView.as_view(), name='login'),
    ...
]
~~~

- views.py (lógica de autenticación)
~~~
class LoginAPIView(APIView):
    permission_classes = [AllowAny]

    def post(self, request):
        email = request.data.get('email')
        contraseña = request.data.get('contraseña')

        try:
            usuario = Usuario.objects.get(email=email)
        except Usuario.DoesNotExist:
            return Response({'error': 'email o contraseña inválidos'}, status=status.HTTP_401_UNAUTHORIZED)

        if usuario.check_password(contraseña):
            token, _ = Token.objects.get_or_create(user=usuario)
            return Response({
                'token': token.key,
                'rol': usuario.rol,
                'username': usuario.username,
            }, status=status.HTTP_200_OK)
        else:
            return Response({'error': 'email o contraseña inválidos'}, status=status.HTTP_401_UNAUTHORIZED)

~~~
### Frontend (Vue, donde se consume la API)

- auth.js (servicio Axios)

~~~

import axios from 'axios';

const api = axios.create({
    baseURL: 'http://localhost:8000/api/',
});

export const login = async (email, password) => {
    const response = await api.post('/login/', { email, contraseña: password });
    return response.data;
};
~~~

- HomePage.vue (interfaz visual)

~~~
async login() {
  try {
    const response = await axios.post('http://127.0.0.1:8000/api/login/', {
      email: this.email,
      contraseña: this.contraseña
    });

    const { token, rol, username } = response.data;

    localStorage.setItem('token', token);
    localStorage.setItem('rol', rol);

    if (rol === 'alumno') {
      this.$router.push('/alumno');
    } else if (rol === 'docente') {
      this.$router.push('/docente');
    }

  } catch (err) {
    this.error = err.response?.data?.error || 'Error al iniciar sesión';
  }
}

~~~
