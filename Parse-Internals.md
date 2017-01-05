* **src/Routers** critical
* all routers extend **ClassesRouter**

    export class UsersRouter extends ClassesRouter {
        handleFind(req) {
            req.params.className = '_User';
            return super.handleFind(req);
        }
        // handleGet 
  
        handleCreate(req) {
            const data = deepcopy(req.body);
            req.body = data;
            req.params.className = '_User';

            return super.handleCreate(req);
        }

        // handleUpdate, handleDelete

        // ...

        mountRoutes() {
            this.route('GET', '/users', req => { return this.handleFind(req); });
            this.route('POST', '/users', req => { return this.handleCreate(req); });
            this.route('GET', '/users/me', req => { return this.handleMe(req); });
            this.route('GET', '/users/:objectId', req => { return this.handleGet(req); });
            this.route('PUT', '/users/:objectId', req => { return this.handleUpdate(req); });
            this.route('DELETE', '/users/:objectId', req => { return this.handleDelete(req); });
            this.route('GET', '/login', req => { return this.handleLogIn(req); });
            this.route('POST', '/logout', req => { return this.handleLogOut(req); });
            this.route('POST', '/requestPasswordReset', req => { return this.handleResetRequest(req); })
        }
    }
    
    export default UsersRouter;
