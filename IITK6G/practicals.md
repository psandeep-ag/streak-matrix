A = np.arange(1,10)
plt.plot(A, A**2,'g-s'); 
plt.grid(1,which='both');
plt.suptitle('$x^2$ versus x')
plt.legend(["Plot"], loc ="lower right");
plt.xlabel('x')
plt.ylabel('$x^2$')


A = np.arange(-5,5,0.01);
plt.plot(A, 1/np.sqrt(2*np.pi)*np.exp(-A**2/2),'g-');
plt.grid(1,which='both');
plt.suptitle('$f_X(x)$ versus x')
plt.legend(["Plot"], loc ="upper right");
plt.xlabel('x')
plt.ylabel('$f_X(x)$')
