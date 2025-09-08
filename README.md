package praticeyoutube;

import java.util.*;

class User {
    protected static int nextId = 1;
    protected int id;
    protected String name;
    protected String phone;
    protected String email;
    protected Date registeredAt;

    public User(String name, String phone, String email) {
        this.id = nextId++;
        this.name = name;
        this.phone = phone;
        this.email = email;
        this.registeredAt = new Date();
    }

    public void display() {
        System.out.println("User[" + id + "]: " + name + " (" + phone + ")");
    }

    public String availabilityStatus() {
        return "N/A";
    }
}

class Rider extends User {
    private String preferredPayment;
    private double rating;
    private int ridesTaken;
    private List<Ride> rideHistory;

    public Rider(String name, String phone, String email, String preferredPayment) {
        super(name, phone, email);
        this.preferredPayment = preferredPayment;
        this.rating = 5.0;
        this.ridesTaken = 0;
        this.rideHistory = new ArrayList<>();
    }

    public Ride requestRide(RideService service, String origin, String destination, double distanceKm, double estimatedTimeMin) {
        return service.requestRide(this, origin, destination, distanceKm, estimatedTimeMin);
    }

    public void addRideToHistory(Ride ride) { rideHistory.add(ride); }
    public void incrementRides() { ridesTaken++; }

    @Override
    public void display() {
        System.out.printf("Rider[%d] %s | Payment: %s | Rating: %.2f | Rides: %d\n",
                id, name, preferredPayment, rating, ridesTaken);
    }

    public void printHistory() {
        System.out.println("Ride history for Rider " + name + ":");
        if (rideHistory.isEmpty()) System.out.println("  No rides yet.");
        for (Ride r : rideHistory) System.out.println("  " + r);
    }
}


class Driver extends User {
    private String vehicleNo;
    private String vehicleType;
    private boolean available;
    private double rating;
    private double totalEarnings;

    public Driver(String name, String phone, String email, String vehicleNo, String vehicleType) {
        super(name, phone, email);
        this.vehicleNo = vehicleNo;
        this.vehicleType = vehicleType;
        this.available = true;
        this.rating = 5.0;
        this.totalEarnings = 0.0;
    }

    public boolean isAvailable() { return available; }
    public void assign() { available = false; }
    public void finishTrip() { available = true; }
    public void addEarnings(double amt) { totalEarnings += amt; }
    public void addRating(double r) { rating = (rating + r) / 2; }

    @Override
    public void display() {
        System.out.printf("Driver[%d] %s | Vehicle: %s (%s) | Avail: %s | Rating: %.2f | Earnings: %.2f\n",
                id, name, vehicleNo, vehicleType, (available ? "Yes" : "No"), rating, totalEarnings);
    }
}


class Ride {
    private static int nextRideId = 1;
    private int rideId;
    private Rider rider;
    private Driver driver;
    private String origin;
    private String destination;
    private double distanceKm;
    private double estimatedTimeMin;
    private double fare;
    private String status;

    public Ride(Rider rider, String origin, String destination, double distanceKm, double estimatedTimeMin) {
        this.rideId = nextRideId++;
        this.rider = rider;
        this.origin = origin;
        this.destination = destination;
        this.distanceKm = distanceKm;
        this.estimatedTimeMin = estimatedTimeMin;
        this.status = "REQUESTED";
    }

    public void setDriver(Driver d) { this.driver = d; }
    public Driver getDriver() { return driver; }
    public Rider getRider() { return rider; }
    public double getDistanceKm() { return distanceKm; }
    public void setFare(double f) { this.fare = f; }
    public double getFare() { return fare; }
    public void setStatus(String s) { this.status = s; }

    @Override
    public String toString() {
        return String.format("Ride[%d] %s -> %s | Dist: %.2f km | Time: %.1f min | Driver: %s | Fare: %.2f | %s",
                rideId, origin, destination, distanceKm, estimatedTimeMin,
                (driver == null ? "unassigned" : driver.name), fare, status);
    }
}


class RideService {
    private List<Driver> drivers = new ArrayList<>();
    private List<Rider> riders = new ArrayList<>();
    private List<Ride> rides = new ArrayList<>();
    private double baseFarePerKm = 10.0;
    private double minimumFare = 25.0;

    public Rider registerRider(String name, String phone, String email, String preferredPayment) {
        Rider r = new Rider(name, phone, email, preferredPayment);
        riders.add(r);
        return r;
    }

    public Driver registerDriver(String name, String phone, String email, String vehicleNo, String vehicleType) {
        Driver d = new Driver(name, phone, email, vehicleNo, vehicleType);
        drivers.add(d);
        return d;
    }

    public Ride requestRide(Rider rider, String origin, String destination, double distanceKm, double estimatedTimeMin) {
        Ride ride = new Ride(rider, origin, destination, distanceKm, estimatedTimeMin);
        rides.add(ride);
        for (Driver d : drivers) {
            if (d.isAvailable()) {
                ride.setDriver(d);
                ride.setStatus("ONGOING");
                d.assign();
                break;
            }
        }
        return ride;
    }

    public void completeRide(Ride ride) {
        double fare = Math.max(minimumFare, ride.getDistanceKm() * baseFarePerKm);
        ride.setFare(fare);
        ride.setStatus("COMPLETED");
        Driver d = ride.getDriver();
        if (d != null) {
            d.addEarnings(fare * 0.8);
            d.finishTrip();
            d.addRating(4.5);
        }
        ride.getRider().incrementRides();
        ride.getRider().addRideToHistory(ride);
    }

    public void printAllRides() { for (Ride r : rides) System.out.println(r); }
    public void printAllDrivers() { for (Driver d : drivers) d.display(); }
}


public class javaAssignment {
    public static void main(String[] args) {
        RideService service = new RideService();

        Driver d1 = service.registerDriver("Ravi", "9000000001", "ravi@drive.com", "KA01AB1234", "Sedan");
        Driver d2 = service.registerDriver("Sunita", "9000000002", "sunita@drive.com", "KA02CD5678", "Hatchback");

        Rider r1 = service.registerRider("Deepa", "8000000001", "deepa@ride.com", "Card");
        Rider r2 = service.registerRider("Karan", "8000000002", "karan@ride.com", "UPI");

        Ride ride1 = r1.requestRide(service, "Station", "Mall", 5.0, 15.0);
        Ride ride2 = r2.requestRide(service, "Airport", "Hotel", 8.0, 20.0);

        service.printAllRides();

        service.completeRide(ride1);
        service.completeRide(ride2);

        System.out.println("\n--- After completion ---");
        service.printAllRides();
        service.printAllDrivers();
        r1.printHistory();
        r2.printHistory();
    }
}

