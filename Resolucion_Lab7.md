# Resolución del Laboratorio 7 (IISSI2)

En este laboratorio se integran dos conceptos fundamentales: **validación de formularios con Formik y Yup**, y **peticiones POST al backend** para la creación de entidades (Restaurantes y Productos).

Esta guía resume los pasos necesarios que debes realizar en el examen para resolver satisfactoriamente los requisitos asociados.

---

## 1. Configuración Inicial
Asegúrate de que tus variables de entorno están correctamente configuradas tanto en el Backend como en el Frontend (en los archivos `.env`). Además, confirma que puedes iniciar sesión en la aplicación.

---

## 2. Validación y Creación de un Restaurante

Para implementar la creación de un restaurante con su formulario debidamente validado, sigue estos pasos:

### 2.1 Modificar `RestaurantEndpoints.js`
Primero debes crear la función que permite realizar la petición HTTP POST al backend.
1. Abre `src/api/RestaurantEndpoints.js`.
2. Añade `post` a las importaciones de `ApiRequestsHelper`.
   ```javascript
   import { get, post } from './helpers/ApiRequestsHelper'
   ```
3. Exporta una nueva función `create`:
   ```javascript
   function create (data) {
     return post('restaurants', data)
   }
   ```
   *No te olvides de añadir `create` en la sentencia `export` al final del archivo.*

### 2.2 Modificar `CreateRestaurantScreen.js`
Aquí centralizaremos la gestión del estado, la validación del formulario y el envío.
1. **Importaciones**: Asegúrate de tener importados `Formik`, `ErrorMessage` (de `formik`), y `yup` (de `yup`). Además, importa la función `create` que hiciste en el paso anterior.
2. **Definir el Esquema de Validación (Yup)**: Crea un `validationSchema` con las reglas esperadas por el backend. Por ejemplo:
   ```javascript
   const validationSchema = yup.object().shape({
     name: yup.string().max(255, 'Name too long').required('Name is required'),
     address: yup.string().max(255, 'Address too long').required('Address is required'),
     postalCode: yup.string().max(255, 'Postal code too long').required('Postal code is required'),
     url: yup.string().nullable().url('Please enter a valid url'),
     shippingCosts: yup.number().positive('Please provide a valid shipping cost value').required('Shipping costs value is required'),
     email: yup.string().nullable().email('Please enter a valid email'),
     phone: yup.string().nullable().max(255, 'Phone too long'),
     restaurantCategoryId: yup.number().positive().integer().required('Restaurant category is required')
   })
   ```
3. **Controlar los Errores del Backend**: Añade una variable de estado al principio de tu componente para almacenar posibles errores que devuelva la API.
   ```javascript
   const [backendErrors, setBackendErrors] = useState([])
   ```
4. **Función `createRestaurant`**: Implementa la función de guardado que enviará los datos y navegará hacia atrás.
   ```javascript
   const createRestaurant = async values => {
     setBackendErrors([])
     try {
       const createdRestaurant = await create(values)
       showMessage({
         message: `Restaurant ${createdRestaurant.name} successfully created`,
         type: 'success',
         style: GlobalStyles.flashStyle,
         titleStyle: GlobalStyles.flashTextStyle
       })
       // Importante enviar { dirty: true } para avisar que los datos han cambiado
       navigation.navigate('RestaurantsScreen', { dirty: true })
     } catch (error) {
       console.log(error)
       setBackendErrors(error.errors)
     }
   }
   ```
5. **Configurar Formik**: Envuelve el JSX del formulario dentro del componente `<Formik>`, pasándole el esquema inicial y la función de envío.
   ```jsx
   <Formik
     validationSchema={validationSchema}
     initialValues={initialRestaurantValues}
     onSubmit={createRestaurant}>
     {({ handleSubmit, setFieldValue, values }) => (
       /* ... Contenido del Formulario ... */
     )}
   </Formik>
   ```
6. **Integrar `<ErrorMessage>` y Errores de Backend**:
   - Para inputs no estándar como `DropdownPicker`, Formik no muestra errores automáticamente. Debes añadir debajo:
     ```jsx
     <ErrorMessage name={'restaurantCategoryId'} render={msg => <TextError>{msg}</TextError>} />
     ```
   - Al final del formulario (antes de cerrar), añade el bloque para renderizar los errores provenientes del backend:
     ```jsx
     {backendErrors &&
       backendErrors.map((error, index) => (
         <TextError key={index}>{error.param}-{error.msg}</TextError>
     ))}
     ```
7. **Disparar el Envío (`Submit`)**: Localiza el componente `<Pressable>` de "Save" y cámbiale la acción de pulsar por:
   ```jsx
   onPress={handleSubmit}
   ```

### 2.3 Refrescar la Lista (`RestaurantsScreen.js`)
Para que al volver a la pantalla inicial se vea el restaurante nuevo:
1. Asegúrate de que tu componente reciba `route`: `export default function RestaurantsScreen({ navigation, route })`
2. En tu `useEffect` que se encarga del fetch inicial, añade `route` al array de dependencias:
   ```javascript
   useEffect(() => {
     if (loggedInUser) {
       fetchRestaurants()
     } else {
       setRestaurants(null)
     }
   }, [loggedInUser, route]) // Se actualiza también si la ruta cambia (como cuando volvemos de crear)
   ```

---

## 3. Validación y Creación de un Producto

El proceso es análogo al de Restaurante, adaptando los campos.

### 3.1 Modificar `ProductEndpoints.js`
1. Añade la importación de `post` de `ApiRequestsHelper`.
2. Crea y exporta la función `create(data) { return post('products', data) }`.

### 3.2 Modificar `CreateProductScreen.js`
1. Importa `Formik`, `ErrorMessage`, `yup` y tu nueva función `create` de `ProductEndpoints`.
2. Define el `validationSchema` de acuerdo al backend. Ej:
   ```javascript
   const validationSchema = yup.object().shape({
     name: yup.string().max(255, 'Name too long').required('Name is required'),
     description: yup.string().nullable().max(255, 'Description too long'),
     price: yup.number().positive('Please provide a valid price').required('Price is required'),
     order: yup.number().nullable().positive().integer(),
     productCategoryId: yup.number().positive().integer().required('Product category is required'),
     availability: yup.boolean()
   })
   ```
3. Añade el estado para errores de backend:
   ```javascript
   const [backendErrors, setBackendErrors] = useState([])
   ```
4. Define la función `createProduct`:
   ```javascript
   const createProduct = async values => {
     setBackendErrors([])
     try {
       const createdProduct = await create(values)
       showMessage({
         message: `Product ${createdProduct.name} successfully created`,
         type: 'success',
         style: GlobalStyles.flashStyle,
         titleStyle: GlobalStyles.flashTextStyle
       })
       // Regresa a la vista de detalle de restaurante refrescando
       navigation.navigate('RestaurantDetailScreen', { id: route.params.id, dirty: true })
     } catch (error) {
       console.log(error)
       setBackendErrors(error.errors)
     }
   }
   ```
   *Nota: Recuerda que `initialProductValues` ya trae el `restaurantId: route.params.id` para saber a qué restaurante pertenece.*
5. Actualiza `<Formik>` pasando el esquema (`validationSchema`) y `onSubmit={createProduct}`.
6. Añade `<ErrorMessage name={'productCategoryId'} render={msg => <TextError>{msg}</TextError>} />` debajo del `DropdownPicker` de categorías de productos.
7. Muestra los `backendErrors` igual que hiciste con restaurantes, y haz que el botón de guardado (Pressable) llame a `handleSubmit`.
8. En `RestaurantDetailScreen.js`, verifica que el `useEffect` que carga los detalles incluye `[route]` como dependencia (suele venir así por defecto).

Con estos pasos, dispondrás de formularios completamente validados a nivel de frontend, manejo correcto de las llamadas de creación y una navegación fluida que refresca las pantallas correspondientes. ¡Mucha suerte en el examen!
