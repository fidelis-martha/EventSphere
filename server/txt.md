Directory	Files we will create
config	database.js, redis.js
controllers	authController.js, eventController.js, registrationController.js
middleware	authMiddleware.js, roleMiddleware.js, errorMiddleware.js
models	userModel.js, eventModel.js, registrationModel.js
routes	authRoutes.js, eventRoutes.js, registrationRoutes.js
services	authService.js, eventService.js, registrationService.js
utils	generateToken.js, ApiError.js
validators	authValidator.js, eventValidator.js, registrationValidator.js 



For example, when an attendee registers for an event:
1. registrationRoutes.js receives the registration request.
2. authMiddleware.js checks whether the user is authenticated.
3. registrationValidator.js validates the submitted data.
4. registrationController.js handles the request.
5. registrationService.js executes the registration business logic.
6. registrationModel.js communicates with Neon PostgreSQL.